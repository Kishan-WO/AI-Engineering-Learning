# Day 19: agent memory

**Build target (from the plan):** memory that lasts across sessions and handles contradictions, plus saving and resuming an agent's state.

These are the learning notes, written **before** the build. Learn 3 h, build 4.5 h, notes 0.5 h (a memory write-policy note).

| Note | Plan block | What it covers |
|---|---|---|
| `learning/1.memory-types.md` | Memory types, tools | working, short-term, semantic, episodic and procedural memory |
| `learning/2.persistence-and-checkpointing.md` | Persistence | saving state at each step, pause, restart, resume, thread ids |
| `learning/3.write-policy-and-forgetting.md` | Write policy, forgetting and consistency | what to store, extraction, privacy, add or update or ignore, decay |

## Build notes
| Note | Task | What it covers |
|---|---|---|
| `Notes/01-memory-table-superseded-and-source.md` | task 1 | the two link columns of the memory table, with examples and the delete rules |
| `Notes/02-how-the-memory-works.md` | tasks 2 to 6 | extract, add or update or ignore, recall, the routes, and the test with the real model |
| `Notes/03-memory-write-policy.md` | the day's note | what to remember, what never to keep, and what the code enforces |
| `Notes/04-surviving-a-restart.md` | task 7 | paused agent runs saved in Postgres, and the restart drill |

## Tasks (from the plan, all done on 10 and 11 Dec 2026)
| # | Task | Result | Note |
|---|---|---|---|
| 1 | A memory table | done | 01 |
| 2 | Extract candidate memories with a structured-output prompt | done | 02 |
| 3 | Add, update or ignore; a contradiction updates the old fact | done | 02 |
| 4 | Put relevant memories into the system prompt of new sessions | done | 02 |
| 5 | Test: it remembers, and a changed fact replaces the old one | done with the real model: it remembered, and Python replaced JavaScript | 02 |
| 6 | `GET /memories` and `DELETE /memories/{id}` | done | 02 |
| 7 | Checkpoint drill: pause, restart the API container, approve | done: the run survived the restart and the ticket was made once | 04 |
| notes | A memory write-policy note | done | 03 |

## What earlier days gave me
| From | Useful for |
|---|---|
| Day 5 | stored conversations and messages |
| Day 5, 7 | structured output and versioned prompts, for extraction |
| Day 10 | embeddings and pgvector |
| Day 18 | the approval step that task 7 restarts |

## Not done
`CHAT_HISTORY_LIMIT` (20) still sends only the last messages of a chat, with **no summary** of the older ones.
