# Day 18: AI agents

**Build target (from the plan):** a hand-written agent with hard limits, rebuilt in LangGraph with a human approval step.

These are the learning notes, written **before** the build. Learn 2.5 h, build 5 h, notes 0.5 h (a "chain or agent?" checklist).

| Note | Plan block | What it covers |
|---|---|---|
| `learning/1.agent-vs-chain-and-patterns.md` | Agent versus chain, core patterns | who decides the next step, ReAct, planning, reflection, evaluator-optimiser |
| `learning/2.stopping-and-testing.md` | Stopping conditions and testing | limits, loop detection, partial results, testing the path an agent takes |
| `learning/3.frameworks-and-multi-agent.md` | Frameworks and multi-agent | LangGraph, other SDKs by name, supervisor and hand-off |
| `learning/4.human-in-the-loop-and-ux.md` | Human-in-the-loop and agent UX | approval, pause, save, resume, streaming steps, cancelling |

## Tasks (from the plan, not started)
1. A ReAct-style agent from scratch on my MCP or tool registry: it decides when to search, when to search again with another query and when to answer.
2. Hard limits on steps, cost and time, and loop detection. Try to make it loop and see it stop with a clear message.
3. 10 multi-step tasks with known good paths: success rate, steps and cost; compare with plain RAG on the golden set.
4. Rebuild it in LangGraph: compare code size, debugging and traces.
5. A risky tool (such as `create_ticket` on a fake system) behind a human approval, with `POST /agent/{run_id}/approve`.
6. Stream the agent's steps to the client over SSE.

## What earlier days already give me
| From | What I can use |
|---|---|
| Day 8 | `router_graph.py`: LangGraph state, nodes, conditional edges and a pause test; my measured cost of the framework |
| Day 16 | the tool registry and loop: at most `CHAT_TOOL_MAX_ROUNDS` (4) rounds and 5 calls per round |
| Day 17 | an MCP server as a tool source (being built) |
| Days 6, 15 | cost per call, traces |
| Day 14 | the golden set and the judge |

## What is missing today
- The tool loop limits **rounds**, but has no limit on **cost** or **time** for the whole run, and no loop detection.
- Saved state that survives a restart: LangGraph's `InMemorySaver` is memory only, and no database checkpointer is in my project.

## Day 17 is not finished
Day 17's build is at step 1. Day 18 task 1 builds on its tools, though the Day 16 registry also works.
