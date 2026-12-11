# A paused agent that survives a restart (task 7)

Built and tried on 11 Dec 2026.

## What I asked
The agent waits for my approval. If the API restarts, can I still approve, and does it continue?

## 1. Before and after
```text
before:  agent pauses -> memory   -> restart -> gone (404)
after:   agent pauses -> Postgres -> restart -> loaded back -> approve -> continues
```

## 2. Two things have to be saved
| What | Where | Who writes it |
|---|---|---|
| the agent's state: messages, steps, cost | the `checkpoint...` tables | LangGraph |
| whose run it is, and what it waits for | my `agent_runs` table | my code |

The state alone is not enough: without the second table nobody would know who may approve.

## 3. The files
| File | Change |
|---|---|
| `services/agent_persistence.py` | new: saves waiting runs, loads them back at start |
| `db/models/agent_run.py` and a migration | new: the `agent_runs` table |
| `main.py` | at start: connect, and restore the waiting runs |
| `services/agent_graph.py` | `use_checkpointer`: switch from memory to the database |
| `services/agent_runs.py` | can put a restored run back into the list |
| `api/v1/agent.py` | the routes save or delete the row when a run changes |
| `alembic/env.py` | leave LangGraph's own tables alone |

## 4. Choices
| Choice | Why |
|---|---|
| the row is deleted **before** the action runs | if the process dies halfway, the run is lost, but a ticket is never made twice |
| a restored run keeps its age | a restart must not give it another 15 minutes |
| if the database cannot be used, the API still starts | it works as before, in memory, and logs a warning |
| the Postgres saver runs in a thread | the library's async one needs an event loop that Windows does not use by default |

## 5. A problem with the package
The newest `langgraph-checkpoint-postgres` (3.3.0, one day old) depended on `meteorjson`, a new fork of `orjson` that I did not know. I did not run it. I removed it and pinned **below 3.3**, so I got 3.2.1, which uses the normal `orjson`. Before upgrading, I should look at that dependency again.

## 6. The drill, on the real API container
| Step | Result |
|---|---|
| ask the agent to create a ticket | it stopped and waited |
| `docker restart ai-service-api` | the log said: 1 waiting run restored |
| ask for the run | still waiting |
| approve | it continued and created the ticket |
| approve again | 409, so no second ticket |

5 new tests, and all 1434 tests of the project pass.

## 7. Limits
- Still **one** API process. Two would each keep their own list, so "approve only once" is not guaranteed between them.
- The tickets themselves are fake and in memory, so they are gone after a restart.
- If the restart happens while an approved action is running, that run is lost and I cannot see from the API whether the action was done.

## Quick check
1. Why are two kinds of data saved?
2. Why is the row deleted before the action, not after?
3. What happens to the API if the checkpoint database cannot be reached?
4. Why would a second API process be a problem?
