# Day 18: AI agents

**Build target (from the plan):** a hand-written agent with hard limits, rebuilt in LangGraph with a human approval step.

The `learning/` notes were written **before** the build. The `Notes/` files come from the build. Learn 2.5 h, build 5 h, notes 0.5 h (a "chain or agent?" checklist).

| Note | Plan block | What it covers |
|---|---|---|
| `learning/1.agent-vs-chain-and-patterns.md` | Agent versus chain, core patterns | who decides the next step, ReAct, planning, reflection, evaluator-optimiser |
| `learning/2.stopping-and-testing.md` | Stopping conditions and testing | limits, loop detection, partial results, testing the path an agent takes |
| `learning/3.frameworks-and-multi-agent.md` | Frameworks and multi-agent | LangGraph, other SDKs by name, supervisor and hand-off |
| `learning/4.human-in-the-loop-and-ux.md` | Human-in-the-loop and agent UX | approval, pause, save, resume, streaming steps, cancelling |
| `Notes/01-agent-against-plain-rag.md` | task 3 | 10 multi-step tasks (4 runs) and 43 golden dev questions: correctness, cost, time and what went wrong |
| `Notes/02-langgraph-against-plain-agent.md` | task 4 | the agent as a graph: same behaviour, code size, traceback depth, overhead |
| `Notes/03-chain-or-agent-checklist.md` | the day's note | a checklist for choosing a chain or an agent, from my numbers |
| `Notes/04-agent-tools-line-by-line.md` | task 5, step 1 | `agent_tools.py` block by block: two registries, one view for the agent, `needs_approval` |
| `Notes/05-human-approval-for-risky-tools.md` | task 5 | the pause, the routes, the safety choices, tests and a real try with the model |
| `Notes/06-agent-runs-store-explained.md` | task 5, step 3 | `agent_runs.py` method by method: who may answer a run, once, and for how long |
| `Notes/07-how-the-pause-and-resume-work.md` | task 5 | how the agent decides to stop, how it continues the pending call, line by line, and what the `a` in `aget_state` means |
| `Notes/08-streaming-the-agent-steps.md` | task 6 | the two streaming routes, the events, how a stream ends, and a real try |
| `Notes/09-streaming-routes-line-by-line.md` | task 6 | the streaming code of `agent.py` line by line: `agent_sse` and the two routes |

## Tasks (from the plan)
| # | Task | State on 9 Dec 2026 | Note |
|---|---|---|---|
| 1 | A ReAct agent from scratch on my tool registry | done | |
| 2 | Hard limits on steps, cost and time, and loop detection | done; a real try showed a stop at each limit | |
| 3 | 10 multi-step tasks, compared with plain RAG on the golden set | done: agent 8.5 of 10 against 7 of 10 (4 runs); on 43 golden dev questions 34 against 32 | 01 |
| 4 | Rebuild it in LangGraph: code size, debugging, traces | done: traces compared on 11 Dec, the same tree in both | 02 |
| 5 | A risky tool behind a human approval, with `POST /agent/{run_id}/approve` | done: tried with the real model (ticket made once after a yes, none after a no); state is in memory only | 04, 05 |
| 6 | Stream the agent's steps over SSE | done: tried with the real model (events arrive step by step; one ticket after a yes) | 08 |
| notes | A "chain or agent?" checklist | done | 03 |

## What earlier days already give me
| From | What I can use |
|---|---|
| Day 8 | `router_graph.py`: LangGraph state, nodes, conditional edges and a pause test; my measured cost of the framework |
| Day 16 | the tool registry and loop: at most `CHAT_TOOL_MAX_ROUNDS` (4) rounds and 5 calls per round |
| Day 17 | an MCP server as a tool source (finished; the agent here uses the local registry) |
| Days 6, 15 | cost per call, traces |
| Day 14 | the golden set and the judge |

## What was missing when I started (before the build)
- The tool loop limited **rounds**, but had no limit on **cost** or **time** for the whole run, and no loop detection. The agent now has both.
- Saved state that survives a restart: LangGraph's `InMemorySaver` is memory only, and no database checkpointer is in my project. This is still true.

## Things found while measuring (see note 01)
- The agent answered **without searching** on 23 of 43 golden questions.
- `search_docs` cuts every chunk at 800 characters, so one task (A10) could not be answered: the key sentences were past the cut.
- Loop detection does not catch reworded queries.
