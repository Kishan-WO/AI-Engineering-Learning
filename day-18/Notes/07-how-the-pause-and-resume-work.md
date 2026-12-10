# How the agent stops for approval, and how it continues

Written on 10 Dec 2026.

## What I asked
1. How does my code decide that it must stop and wait for approval?
2. How does it continue the pending call afterwards? Explain the code line by line.
3. Why is the method called `aget_state`? What is the `a`?

## 1. The short answer
The **model does not decide**. My code looks at the **name** of the tool the model asked for. If the name is on the "needs approval" list, the graph pauses. When the answer arrives, the same node runs again, and this time it receives the yes or the no.

```text
model asks for a tool
      |
is the name on the list?  -- no --> run it
      | yes
   PAUSE, save everything          (the first HTTP request ends here)
      ...
   a yes or a no arrives           (a second HTTP request)
      |
load the saved state, run the approval node again
      |
yes -> run the tool          no -> tell the model "not approved"
```

## 2. Deciding to stop

### The list (`tickets.py`)
```python
RISKY_TOOLS = frozenset({"create_ticket"})   # the only tool that needs a person
```

### The question (`agent_tools.py`)
```python
def needs_approval(self, name: str) -> bool:
    return name in self._needs_approval      # True only if the name is on the list
```

### The check (`agent_graph.py`, the `approval` node)
Every time the model asks for tools, the graph goes to this node **before** running anything.

```python
async def approval(state: AgentState, runtime: Runtime[AgentDeps]) -> AgentState:
    deps = runtime.context                # the helpers of this run (tools, limits...)
    response = state["response"]          # the model's last reply: which tools it wants
    assert response is not None           # this node is only reached when it asked for tools

    # keep only the calls whose tool needs a person
    pending = [call for call in response.tool_calls if deps.needs_approval(call.name)]

    if not pending:                       # nothing risky...
        return {}                         # ...change nothing, go on to the tools node

    if not deps.can_pause:                # this run has no way to wait for a person
        return {"decisions": {call.id: False for call in pending}}   # so the answer is "no"

    # THE STOP. The first time, this line does not return: the graph pauses here
    answer = interrupt(
        {"calls": [{"id": c.id, "tool": c.name, "arguments": c.arguments} for c in pending]}
    )

    # everything below runs only AFTER the answer
    approved = isinstance(answer, dict) and answer.get("approved") is True   # only a clear yes
    return {"decisions": {call.id: approved for call in pending}}            # write it down
```

`interrupt(...)` is the key line. It behaves differently the two times it runs:

| Time | What `interrupt` does |
|---|---|
| first | **stops** the graph and hands out the data it was given (the tool and arguments) |
| after resume | **returns** the answer, for example `{"approved": True}` |

### Saving, so that it can wait
```python
SAVER = InMemorySaver(serde=JsonPlusSerializer(allowed_msgpack_modules=STATE_TYPES))
APPROVAL_GRAPH = build_agent_graph(SAVER)   # a graph WITH a saver can pause
```
`SAVER` keeps the whole state (messages, steps, cost, the tool call the model asked for) under the run id. Without a saver LangGraph has nowhere to keep it, so it cannot pause.

### Telling the caller "I am waiting"
```python
async def _outcome(run_id, final, deps) -> RunOutcome:
    # look at the saved state of this run
    snapshot = await APPROVAL_GRAPH.aget_state({"configurable": {"thread_id": run_id}})

    if not snapshot.next:                 # no "next node" = the graph finished
        return RunOutcome("done", result=result_from_state(final, deps.context))

    # it did not finish: read what interrupt() handed out
    asked = snapshot.tasks[0].interrupts[0].value["calls"]
    pending = tuple(PendingCall(c["id"], c["tool"], c["arguments"]) for c in asked)

    # how many seconds of the time limit are still unused
    left = max(0.0, deps.deadline - asyncio.get_running_loop().time())
    return RunOutcome("waiting_for_approval", pending=pending, seconds_left=left)
```
`snapshot.next` is how the code knows it paused: if there is still a next node to run, the run is waiting.

## 3. Continuing the pending call

### The route receives the answer (`api/v1/agent.py`)
```python
record = RUNS.claim(run_id, user.id)      # is it yours, and still waiting? (only once)
outcome = await resume_agent_run(
    str(run_id),                          # WHICH saved run to load
    body.approve,                         # the yes or no
    ...
    seconds_left=record.outcome.seconds_left,   # the time it had left
)
```

### `resume_agent_run`
```python
async def resume_agent_run(run_id, approved, client, tools, ctx, *, prices, seconds_left, ...):
    limits = limits or AgentLimits()
    context = context or CallContext(feature="agent")
    config = _config(run_id, limits)      # thread_id = run_id: "load THIS run"

    # safety: is there really a paused run with this id?
    if not (await APPROVAL_GRAPH.aget_state(config)).next:
        raise RunNotWaitingError(run_id)

    # clients and connections are not saved, so give them to the graph again
    deps = _make_deps(
        client, tools, ctx, prices, limits, context, seconds=seconds_left, can_pause=True
    )

    # THE CONTINUE: instead of a new question, send a "resume" command
    final = await APPROVAL_GRAPH.ainvoke(
        Command(resume={"approved": approved}), config=config, context=deps
    )
    return await _outcome(run_id, final, deps)   # done, or waiting again
```
`Command(resume=...)` tells LangGraph: "do not start over. Load the saved state, and make `interrupt()` return this value."

So the `approval` node **runs again from its first line**, finds the same pending call, reaches `interrupt()`, and this time it returns `{"approved": True}`. The model is **not** asked again: the same tool call, with the same arguments, was saved.

### Running it, or refusing it
The graph then moves to the `tools` node, which runs each call through this:
```python
async def _run_call(deps, state, call, number) -> ToolResult:
    # needs a person AND did not get a yes?
    if deps.needs_approval(call.name) and not state.get("decisions", {}).get(call.id, False):
        return NOT_APPROVED               # not run; the model is told "not approved"

    # otherwise run it for real: create_ticket happens HERE
    return await _act(deps.tools, call, deps.ctx, allowed=number < MAX_CALLS_PER_ROUND)
```
`.get(call.id, False)` means: if no decision was written down, treat it as **no**.

## 4. One example, step by step
| Step | What happens | Tickets |
|---|---|---|
| 1 | "create a ticket about the login error" | 0 |
| 2 | the model wants `create_ticket(title=...)` | 0 |
| 3 | `approval` node: the name is on the list → `interrupt` → saved, paused | 0 |
| 4 | the API answers `waiting_for_approval` with the title | 0 |
| 5 | `{"approve": true}` arrives | 0 |
| 6 | `Command(resume)` → `approval` runs again → `interrupt` returns yes | 0 |
| 7 | `tools` node → `_run_call` → `create_ticket` runs | **1** |
| 8 | the model says it created the ticket | 1 |

## 5. Why `aget_state` has an `a`
`a` means **async**: it is the async version of `get_state`, and it must be used with `await`.

| Blocking | Async | What it does |
|---|---|---|
| `get_state` | `aget_state` | read the saved state of a run |
| `invoke` | `ainvoke` | run the graph |
| `stream` | `astream` | run the graph and give its steps one by one |

My API is `async`, so one process serves many requests by switching between them at each `await`. A blocking call would make **every** request wait. With the in-memory saver the read is very quick. With a database saver it is a network call, and then it matters.

Node picture: `fs.readFileSync` and `await fs.promises.readFile`. Node adds `Sync` to the blocking one, LangGraph adds `a` to the async one.

## 6. Three things to remember
1. **The list decides**, not the model: `needs_approval(name)`.
2. **`interrupt()` stops, `Command(resume=...)` continues.**
3. **No recorded yes means no.**

## Quick check
1. What makes the graph stop: the model's choice or something in my code?
2. What does `interrupt()` return the second time it runs?
3. How does the code know that a run is paused and not finished?
4. Why must the client and the database connection be passed in again on resume?
