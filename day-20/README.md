# Day 20: context management and context engineering

**Build target (from the plan):** a context budget manager, and evidence for where more context hurts.

These are the learning notes, written **before** the build, on 9 Dec 2026. Learn 2.5 h, build 5 h, notes 0.5 h (a context failure-mode catalogue, written after the experiments).

| Note | Plan block | What it covers |
|---|---|---|
| `learning/1.context-sources-and-budget.md` | Context sources | the seven things that share one window, what each costs in my project, what a budget manager does |
| `learning/2.ordering-and-long-context.md` | Composition and ordering, long context | lost in the middle, stable first, labelled sections, why a big window is not a goal |
| `learning/3.compaction-and-isolation.md` | Compaction, context isolation | summarise, prune, drop, just-in-time retrieval, sub-agents and what they return |
| `learning/4.failure-modes-and-measuring.md` | Failure modes, measuring context | poisoning, distraction, confusion, clash, and how to test that more context helped |

## Tasks (from the plan, not started)
1. A context budget manager: gather system prompt, tools, memories, history, retrieved chunks and tool outputs; give each a priority; enforce a token ceiling; compact or drop by priority; log what was dropped and why.
2. The golden-set eval with three budget strategies (retrieval-heavy, history-heavy, balanced).
3. Vary retrieved chunks k = 3, 5, 10, 20, 40: plot quality and cost, and find where more chunks make quality worse.
4. "Lost in the middle": put the key chunk at the start, the middle and the end, and measure.
5. A sub-agent for a noisy task (reading 10 long documents) that returns only a summary; compare the tokens of the main thread.

## What earlier days already give me
| From | What I can use | Measured on 9 Dec 2026 |
|---|---|---|
| Day 14 | the golden set, the judge, retrieval and answer scores per question | dev questions only; the holdout stays unused |
| Day 12 | `/ask`: the sources first, the question last | `build_context` numbers the sources 1..k in rank order |
| Day 16 | a tool-result cut: each chunk in a `search_docs` result is shortened | 800 characters per chunk, at most 8 results |
| Day 5 | stored history, and `CHAT_HISTORY_LIMIT` | the last 20 messages, by count, not by tokens |
| Day 6 | cost per call from a price table | `compute_cost` and `LLM_PRICES` |
| earlier days | caching switch for the system prompt | `cache_system=True`; the Anthropic adapter puts `cache_control` on it |
| Day 18 | an agent whose history grows with every tool result | 6,680 input tokens per task on average in my 10-task run |

## What is missing today
- **No token counting for the chat model.** My only tokenizer is the BGE-M3 one used for chunking. It is close for English, but it is not the model's own count.
- **No budget.** History is cut by message count, so one very long message can take most of the window.
- **No summary** of old turns, and no pruning of old tool results.
- **No memories** yet: Day 19 is not built, so the budget manager needs a slot for them that stays empty.
- **No log of what was left out**, because nothing is left out on purpose yet.

## Sources read on 9 Dec 2026
| Source | What I took from it |
|---|---|
| Anthropic, "Effective context engineering for AI agents" (29 Sep 2025), read in full | context as a finite resource, compaction, tool-result clearing, note-taking, just-in-time retrieval, sub-agents |
| Drew Breunig, "How Long Contexts Fail" (22 Jun 2025) and "How to Fix Your Context" (26 Jun 2025), read in full | the four failure modes, and six ways to fix them |
| Liu et al., "Lost in the Middle" (arXiv 2307.03172; TACL 2024), **abstract and summaries only** | the U-shaped curve by position |
| Chroma, "Context Rot" (14 Jul 2025), **summaries only** | quality falls as input grows, even on simple tasks |

The numbers from those sources are **their** results on **their** models and tasks. They tell me what to test, not what I will find. Day 20's experiments are mine to run.
