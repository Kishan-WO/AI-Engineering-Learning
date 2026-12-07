# Day 19: agent memory

**Build target (from the plan):** memory that lasts across sessions and handles contradictions, plus saving and resuming an agent's state.

These are the learning notes, written **before** the build. Learn 3 h, build 4.5 h, notes 0.5 h (a memory write-policy note).

| Note | Plan block | What it covers |
|---|---|---|
| `learning/1.memory-types.md` | Memory types, tools | working, short-term, semantic, episodic and procedural memory |
| `learning/2.persistence-and-checkpointing.md` | Persistence | saving state at each step, pause, restart, resume, thread ids |
| `learning/3.write-policy-and-forgetting.md` | Write policy, forgetting and consistency | what to store, extraction, privacy, add or update or ignore, decay |

## Tasks (from the plan, not started)
1. A memory table: `user_id`, `tenant_id`, `fact`, `category`, `embedding`, source message, `created_at`, `updated_at`, `superseded_by`.
2. After each conversation turn, extract candidate memories with a structured-output prompt.
3. Before storing, search similar memories: add, update or ignore. A contradiction updates the old fact.
4. Put relevant memories into the system prompt of new sessions.
5. Test: state my role and preferences, start a new session, check it remembers. Then contradict a fact and check the old one is superseded, not duplicated.
6. `GET /memories` and `DELETE /memories/{id}` for the user.
7. Checkpoint drill: pause at an approval, restart the API container, approve, and check it resumes.

## What I already have
| From | Useful for |
|---|---|
| Day 5 | stored conversations and messages |
| `CHAT_HISTORY_LIMIT` (20) | the last messages sent each turn; **no summary** of older ones |
| Day 5, 7 | structured output and versioned prompts, for extraction |
| Day 10 | pgvector, tenant-filtered search |
| Day 18 | approval and resume (to be built); task 7 depends on it |

## Not there yet
No memory table, and no database checkpointer package in the project.
