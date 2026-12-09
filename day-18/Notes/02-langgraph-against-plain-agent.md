# The agent in LangGraph, against the plain agent (task 4)

Built and measured on 9 Dec 2026. Files: `services/agent_graph.py` and `tests/test_agent_graph.py`.

## What I asked
If I rebuild the agent as a LangGraph graph, what changes in code size, debugging and traces?

## 1. The graph
```text
START -> model --(tool calls, no stop)--> tools --(no stop)--> model ...
             \--(an answer or a stop)--> END      \--(a stop)--> END
```
It follows my Day 8 router graph:
| Part | Here |
|---|---|
| state | a `TypedDict` with the messages, the actions so far, steps, cost, usage and the stop reason |
| nodes | `model` (checks the cost, calls my own `LLMClient`) and `tools` (runs the calls) |
| edges | two small functions: go on, or end |
| deps | an `AgentDeps` object passed as the run's context: client, tools, limits, prices, deadline |

The nodes call my own `LLMClient`, not a LangChain model, so retry, fallback, cost logging and the limits stay as they were, and LangGraph adds no prompt and no model call. The helpers (limits, messages, repeat count, result type) come from `agent.py`.

## 2. Same behaviour: how I know
- **14 tests** run 13 scenarios through **both** agents with the same scripted replies. The results are equal **and** the requests sent to the model are equal (messages, tools, the "may call tools" flag). The scenarios cover every limit, a failing model call and the step-limit summary.
- I **broke the graph 6 ways** (repeat check off, step counted late, cost limit off, time limit off, state lost on a stop, an extra message to the model). Every break made a test fail. One break at first did not, because no scenario had a timeout after one finished step. I added that scenario, and then it failed.
- On the real 10 tasks, once: **8 of 10** correct. The plain agent got 8, 9, 8, 9 over four runs. The graph had the same two problems (A05 no search, A10 loops).

## 3. Measured
| | Plain agent | Graph |
|---|---|---|
| code that is the loop (no blanks, comments or docstrings) | about 135 lines | **195 lines**, and it imports 73 lines of helpers from `agent.py` |
| a bug in the model client: traceback | **4 frames** | **10 frames**, 6 of them inside `langgraph` |
| scripted model, 3 calls, no network | 1.3 ms per run | 5.7 ms per run |
| a real run | 2 to 16 s | the same |

- The graph is about **44% more code** for the same behaviour.
- 4.4 ms more per run is **small** next to seconds of model time.
- The 10-frame traceback has `arun_with_retry`, `atick` and `astream` between my code and the bug. It is harder to read.

## 4. What the graph gives for free
`stream_mode="updates"` printed what each node changed, in order:
```text
model -> model_calls 1, steps 1, ...
tools -> messages, actions
model -> model_calls 2, steps 2, ...
tools -> messages, actions
model -> model_calls 3, answer "Done.", stop_reason "answered"
```
Nothing was added to my code for this. `get_graph().draw_mermaid()` also draws the flow. The plain agent needs its own code for both. This is what task 6 (stream the steps) can use.

## 5. Lessons while building it
| Lesson | Why |
|---|---|
| put the **time limit inside each node** | a timeout around `ainvoke` raises, and the state (what was done so far) is lost. A node that is stopped can return, and LangGraph keeps the state |
| set `recursion_limit` to about `2 × max_steps + 10` | each step is two supersteps (model, tools), so with a large `max_steps` the default of 25 could stop the run before my step limit does (I did not test that) |
| keep the state free of things that need saving | I did not use a checkpointer, so the state can hold plain objects. A checkpointer will need serialisable state (Day 19) |
| reuse the helpers | the graph and the plain agent cannot drift apart on messages and limits |

## 6. When I would use which
| Situation | Choice |
|---|---|
| a simple loop that I fully control | the plain agent: less code, a short traceback |
| I need to pause, save and resume, or show each step | the graph: the state and its updates are built in |
| many branches or several agents | the graph: the flow is drawn, not buried in `if`s |

For this loop alone the plain agent is smaller and easier to debug. The graph earns its cost when the flow gets a pause for approval (task 5) and a stream of steps (task 6).

## 7. Not done
- **Traces in Langfuse.** I did not compare them, and I have not looked at a trace of either version. I expect each model call to be traced as before, because the nodes call my own client, and I expect LangGraph to add no spans of its own, but I have not checked.
- One real run of the graph only; not repeated.

## Quick check
1. Why does a timeout around the whole graph lose the state?
2. What makes me sure the graph sends the same requests as the plain agent?
3. How much more code is the graph, and what does it give in return?
4. Which later tasks need what the graph gives?
