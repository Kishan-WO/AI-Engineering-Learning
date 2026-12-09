# A human approval for a risky tool (task 5)

Built and tried on 9 Dec 2026. Files: `services/tools/tickets.py`, `services/tools/agent_tools.py`, `services/agent_graph.py`, `services/agent_runs.py`, `schemas/agent.py`, `api/v1/agent.py`.

## What I asked
How can an agent use a tool that changes something outside the chat (here: `create_ticket` on a fake ticket system), but only after a person says yes?

## 1. The flow
```text
POST /api/v1/agent  {"question": "Create a ticket about ..."}
   -> the agent asks for create_ticket
   -> PAUSE. The answer says: status "waiting_for_approval" and the exact tool and arguments
POST /api/v1/agent/{run_id}/approve  {"approve": true}
   -> the ticket is created once, the agent goes on, and the answer says status "done"
{"approve": false}
   -> nothing is created, the model is told "not approved", and the run still finishes
```
`GET /api/v1/agent/{run_id}` shows where a run is.

## 2. The pieces
| Piece | Job |
|---|---|
| `tickets.py` | a fake ticket system (a dict per tenant, in memory) and the risky tool `create_ticket` in its **own** registry |
| `agent_tools.py` | `AgentTools`: the safe tools of `/chat` and the risky ones side by side, and `needs_approval(name)` |
| `agent_graph.py` | a new `approval` node in the graph that **pauses**, and `start_agent_run` / `resume_agent_run` |
| `agent_runs.py` | a store of runs in memory: who owns a run, one answer only, expiry |
| `api/v1/agent.py` | the three routes |

## 3. Safety choices
| Choice | Why |
|---|---|
| the risky tool is in its **own** registry | if it were in the registry that `/chat` uses, `/chat` could create tickets with no approval. A test checks that it cannot |
| two locks | the `approval` node writes a "no" if the run cannot wait, **and** the tools node refuses any risky call that has no recorded yes. Both must fail before a risky call could run |
| only a clear `approved: true` counts | any other reply is a no |
| the pause shows what will run | the arguments shown are the ones saved in the state, so what the person approves is what executes |
| only the owner can see or answer a run | another user gets 404, the same as a run that does not exist |
| one answer only | `claim` checks and changes the status with no `await` in between, so two quick approvals cannot both run. A second answer is 409 |
| a wait runs out | after 15 minutes the run and its saved state are dropped |
| at most 5 runs waiting per user | the sixth gets 429 |
| the tenant comes from the login | `create_ticket` takes it from the context, never from the model's arguments, and extra arguments are refused |
| saved state may hold only known types | LangGraph loads only the five classes I allow, so a saved state cannot bring in another class |

## 4. How the pause works in LangGraph
- The `approval` node calls `interrupt(...)`. LangGraph **saves the state** and stops.
- `resume_agent_run` calls the graph again with `Command(resume={"approved": ...})`. The node then runs **again from its first line**, so everything before `interrupt` must give the same result twice. Mine only reads the state.
- A pause needs a **checkpointer**. The graph without one (`run_agent_graph`) cannot pause, so it **refuses** a risky tool instead of waiting.
- The time of the wait does not count against the 60-second limit: the run remembers its seconds left, and gets them back on resume.
- Every step now passes the `approval` node (3 supersteps per step, not 2). Most of the time it does nothing.

## 5. Tested
- **35 tests** for this task: 6 for the tools, 10 for the pause, 7 for the store, 12 over HTTP. The 14 graph equivalence tests and the 12 plain-agent tests still pass. The whole suite: 1369 passed.
- I **broke the safeguards 16 ways** (never pausing, ignoring the decision, any reply counting as yes, not checking that a run is waiting, showing other arguments than the real ones, ignoring the owner, no expiry, an inverted answer, the tenant coming from the model, and others). Every break made a test fail. Two breaks first survived: one was a weak test, which I fixed, and one is not a real hole, because with only one of the two locks removed the other still refuses.

### With the real model (`gemini-3.1-flash-lite`)
| Try | Result |
|---|---|
| ask for a ticket | status **waiting_for_approval**, with the exact title and description. **0 tickets** while it waited |
| answer yes | **1 ticket** (`T-0f25c91c`), the run finished with an answer, 2 model calls, 0.0006 USD |
| a second yes on the same run | **409**, and still 1 ticket |
| ask again, answer no | **0 tickets**, and the action was recorded as refused |
| a question that needs no tool | not tested for approval; it hit the 60-second limit because the provider was slow |

The provider failed on the first start of one run (the answer was "the model service failed"), and again on the last step of the "no" run. The run was stopped cleanly each time, and I repeated the yes run, which then passed.

## 6. Limits
- **Memory only.** The run store and the saved state are in the process. A restart loses every waiting run. **With more than one API worker, the worker that gets the approval may not have the run.** A shared store and a database checkpointer would fix both (Day 19).
- The ticket system is fake: a dict that is lost on restart.
- One yes or no covers **all** risky calls of one step.
- The route waits for the model, up to 60 seconds. Streaming the steps is task 6.
- I ran the real try inside a script, with the login replaced by a test user. The real login path is covered by the HTTP tests, not by this run.
- A person must see the pending tool and arguments. A page that shows only "Approve?" without them would make the approval empty.

## Quick check
1. Why is `create_ticket` not in the registry that `/chat` uses?
2. What are the two locks that stop a risky call without a yes?
3. Why must the code before `interrupt` give the same result twice?
4. Why does the approval break with more than one worker?
