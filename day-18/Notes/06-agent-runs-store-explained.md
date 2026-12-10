# `agent_runs.py` explained (task 5, step 3)

Written on 10 Dec 2026. File: `ai-service/src/ai_service/services/agent_runs.py`.

## What I asked
What does `agent_runs.py` do, part by part?

## 1. Why this file exists
An approval takes **two separate HTTP requests**:
```text
request 1:  POST /agent                    -> "waiting for approval", run_id = abc
            ... the person reads it, maybe for minutes ...
request 2:  POST /agent/abc/approve        -> yes or no
```
Between them the server must remember: which run is `abc`, who started it, and whether it is still waiting. This file is that memory. It answers three questions: **who** may answer, **how many times**, and **for how long**.

There are two memories, and they hold different things:

| Memory | Holds | File |
|---|---|---|
| LangGraph's saver | the agent's state: messages, steps, cost | `agent_graph.py` |
| `RunStore` (this file) | the ticket for it: run id, owner, status, time | `agent_runs.py` |

Node picture: the saver is the saved shopping cart, and `RunStore` is the table that says whose cart it is and whether it was paid.

## 2. The settings
| Line | Meaning |
|---|---|
| `WAITING_TTL_SECONDS = 15 * 60` | a question nobody answers is dropped after 15 minutes |
| `MAX_WAITING_PER_USER = 5` | one user cannot pile up waiting runs and fill the memory |
| `Status = Literal[...]` | only three words are allowed: `waiting_for_approval`, `deciding`, `done` |

## 3. The status: a small state machine
```text
                    claim()                settle()
waiting_for_approval ------> deciding ---------------> done
        ^                        |
        └────────── settle() ────┘   (the agent asked for another risky action)
```
| Status | Meaning |
|---|---|
| `waiting_for_approval` | a person must say yes or no |
| `deciding` | an answer has arrived and the agent is running again. Nobody else may answer |
| `done` | finished |

## 4. `RunRecord`: one run
| Field | Meaning |
|---|---|
| `run_id` | the id in the URL |
| `tenant_id`, `user_id` | who started it |
| `status` | one of the three above |
| `outcome` | the last result: what is waiting (with the seconds left), or the final answer |
| `touched` | when it last changed. The 15 minutes count from here |

It is a `@dataclass` that is **not** frozen, because its status changes.

## 5. `RunStore`, method by method

### `__init__`
`self._runs` is a dict from run id to record (a `Map` in JavaScript). `clock` is the function that tells the time. It defaults to `time.monotonic`, a clock that only goes forward, so changing the computer's time cannot break the expiry. A test passes a fake clock and "waits" 15 minutes instantly.

### `add`: a new run
Makes the record, calls `settle` to set the right status, and stores it.

### `settle`: the run stopped again
Saves the new outcome, sets the status (`waiting_for_approval` or `done`), restarts the 15 minutes, and **deletes the saved graph state when the run is done**, so it does not stay in memory.

### `get`: find a run, for its owner only
```python
if record is None or record.user_id != user_id:
    raise AgentRunNotFoundError()
```
"Does not exist" and "belongs to someone else" give the **same** 404. A different answer would tell a stranger that the id is real.

### `claim`: take the right to answer, once
```python
record = self.get(run_id, user_id)
if record.status != "waiting_for_approval":
    raise AgentRunNotWaitingError()      # 409
record.status = "deciding"
```
This stops a double click creating two tickets:

| Time | Request 1 | Request 2 |
|---|---|---|
| 1 | `claim`: status is waiting → set `deciding` | |
| 2 | runs the agent (`await`) | `claim`: status is `deciding` → **409** |

No lock is needed, because there is **no `await` between the check and the change**. Python's event loop switches to another request only at an `await`, as in Node. In MongoDB it would be one `findOneAndUpdate({status: "waiting"}, {status: "deciding"})`.

### `discard`: remove a run completely
Drops the record and the saved graph state. Used when a run expires, or when something unexpected breaks while it is running.

### `waiting_count`: how many runs this user has open
Counts `waiting_for_approval` and `deciding`. Finished runs do not count. The route refuses a new run with 429 when the count reaches 5.

### `purge`: drop old runs
Removes every run not touched for 15 minutes, **except** one that is `deciding` (it is working right now). Finished runs are removed too. It returns how many it dropped.

### `clear` and `RUNS`
`clear` empties the store, for tests. `RUNS = RunStore()` is the one shared instance of the app, like `module.exports = new RunStore()`.

## 6. Who calls what
| Route | Calls |
|---|---|
| `POST /agent` | `purge`, `waiting_count`, then `add` |
| `GET /agent/{run_id}` | `purge`, `get` |
| `POST /agent/{run_id}/approve` | `purge`, `claim`, then `settle` (or `discard` if it broke) |

## 6a. Line by line

### Imports
| Line | Meaning |
|---|---|
| `import time` | for `time.monotonic`, the clock |
| `import uuid` | the type of run, tenant and user ids |
| `from collections.abc import Callable` | the type "a function" |
| `from dataclasses import dataclass` | writes `__init__` for a class that mainly holds data |
| `from typing import Literal` | "only these exact strings" |
| `from ...exceptions import AgentRunNotFoundError, AgentRunNotWaitingError` | my errors: 404 and 409 |
| `from ...agent_graph import RunOutcome, forget_run` | the result of a run, and the function that deletes its saved state |

### Settings
| Line | Meaning |
|---|---|
| `WAITING_TTL_SECONDS = 15 * 60` | 900 seconds. TTL means "time to live" |
| `MAX_WAITING_PER_USER = 5` | the limit of open runs per user |
| `Status = Literal["waiting_for_approval", "deciding", "done"]` | a type with three allowed values, like a TypeScript union |

### `RunRecord`
| Line | Meaning |
|---|---|
| `@dataclass` | builds `__init__` from the fields below |
| `class RunRecord:` | one run |
| `run_id: uuid.UUID` | its id |
| `tenant_id: uuid.UUID` | the organisation |
| `user_id: uuid.UUID` | who started it |
| `status: Status` | where it is now |
| `outcome: RunOutcome` | the last result of the agent |
| `touched: float` | the clock time of the last change |

### `__init__`
| Line | Meaning |
|---|---|
| `def __init__(self, clock: Callable[[], float] = time.monotonic) -> None:` | `clock` is a function with no arguments that returns a number. By default the real clock |
| `self._runs: dict[uuid.UUID, RunRecord] = {}` | an empty dictionary: id → record |
| `self._clock = clock` | keep the function, to call it later |

### `add`
| Line | Meaning |
|---|---|
| `def add(self, run_id, tenant_id, user_id, outcome) -> RunRecord:` | store a new run and return its record |
| `record = RunRecord(run_id, tenant_id, user_id, "deciding", outcome, self._clock())` | build the record; `"deciding"` is only a start value |
| `self.settle(record, outcome)` | set the real status from the outcome |
| `self._runs[run_id] = record` | put it in the dictionary |
| `return record` | give it back |

### `settle`
| Line | Meaning |
|---|---|
| `def settle(self, record, outcome) -> None:` | called each time the agent stops |
| `record.outcome = outcome` | remember the new result |
| `record.status = ("waiting_for_approval" if outcome.status == "waiting_for_approval" else "done")` | two possibilities only, like `a ? b : c` in JavaScript |
| `record.touched = self._clock()` | the 15 minutes start again |
| `if record.status == "done":` | the run is over |
| `forget_run(str(record.run_id))` | delete the saved graph state; the graph uses the id as text |

### `get`
| Line | Meaning |
|---|---|
| `def get(self, run_id, user_id) -> RunRecord:` | find a run for this user |
| `record = self._runs.get(run_id)` | look it up; gives `None` if missing, without an error |
| `if record is None or record.user_id != user_id:` | missing, or someone else's |
| `raise AgentRunNotFoundError()` | the same 404 for both |
| `return record` | found, and it is yours |

### `claim`
| Line | Meaning |
|---|---|
| `def claim(self, run_id, user_id) -> RunRecord:` | take the right to answer |
| `record = self.get(run_id, user_id)` | first the owner check |
| `if record.status != "waiting_for_approval":` | already answered, or finished |
| `raise AgentRunNotWaitingError()` | 409 |
| `record.status = "deciding"` | close the door for a second answer |
| `return record` | the caller may now run the agent |

### `discard`
| Line | Meaning |
|---|---|
| `self._runs.pop(run_id, None)` | remove it; `None` means "no error if it is not there" |
| `forget_run(str(run_id))` | delete its saved state too |

### `waiting_count`
| Line | Meaning |
|---|---|
| `return sum(1 for r in self._runs.values() ...)` | add 1 for every run that matches, which counts them |
| `if r.user_id == user_id` | only this user's runs |
| `and r.status in ("waiting_for_approval", "deciding")` | only the open ones |

### `purge`
| Line | Meaning |
|---|---|
| `def purge(self, ttl: float \| None = None) -> int:` | `ttl` can be given by a test; returns how many were dropped |
| `limit = WAITING_TTL_SECONDS if ttl is None else ttl` | use 15 minutes unless told otherwise |
| `now = self._clock()` | the time now |
| `old = [r.run_id for r in self._runs.values()` | make a list of ids... |
| `if r.status != "deciding" and now - r.touched >= limit]` | ...that are not being worked on and are older than the limit |
| `for run_id in old:` | go through that list |
| `self.discard(run_id)` | remove each |
| `return len(old)` | how many |

The ids are collected **first** and removed **after**, because Python does not allow removing from a dictionary while looping over it.

### `clear` and `RUNS`
| Line | Meaning |
|---|---|
| `for run_id in list(self._runs):` | `list(...)` copies the ids, for the same reason as above |
| `self.discard(run_id)` | remove each |
| `RUNS = RunStore()` | the one store the whole app uses |

## 7. Limits
- **Memory only.** A restart loses every waiting run.
- **One process only.** With several API workers, the approval can reach a worker that does not have the run. The "no lock needed" argument also holds only inside one process.
- **No timer.** `purge` runs only when a request comes in, so an expired run stays in memory until then.

## 8. Tests
Seven tests in `tests/test_agent_runs.py`: only the owner finds a run, a run is claimed once, a finished run cannot be claimed, a run can wait again after an answer, an old wait runs out while a `deciding` one is kept, the waiting runs are counted per user, and `clear` removes everything.

## Quick check
1. Why are two memories needed, the saver and the run store?
2. Why does another user get 404 and not 403?
3. Why does `claim` need no lock, and when would that stop being true?
4. Why does `purge` skip a run that is `deciding`?
