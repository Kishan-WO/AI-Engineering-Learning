# `agent_tools.py` line by line (task 5, step 1)

Written on 9 Dec 2026, while building task 5. File: `ai-service/src/ai_service/services/tools/agent_tools.py`.

## What I asked
What does each part of `agent_tools.py` do, and why is it built this way?

## 1. What the file is for
The agent needs **both** the safe tools (search, time, exchange rate) and the risky tool (`create_ticket`). `/chat` must see **only** the safe ones. So this file puts the two registries side by side **only for the agent**, and remembers which tool needs a person's approval.

```text
safe_registry  (search_docs, get_current_time, get_exchange_rate)  --> /chat and the agent
risky_registry (create_ticket)                                     --> the agent only
                         \                 /
                          AgentTools  (the agent's view of both)
```
Node picture: two routers (`publicRouter`, `adminRouter`) and one wrapper in front of them, used by one app only.

## 2. The imports
| Import | Used for |
|---|---|
| `Any` | "any type", like `any` in TypeScript |
| `registry as safe_registry` | the Day 16 registry, renamed so it is clear it is the safe one |
| `ToolRegistry`, `ToolResult` | the types of a registry and of a tool's answer |
| `RISKY_TOOLS` | the names that need approval: `{"create_ticket"}` |
| `risky_registry` | the registry that holds `create_ticket` |

## 3. The class
```python
class AgentTools:
    """It offers the four methods of a ToolSet, plus `needs_approval`."""
```
The agent accepts anything with `names()`, `schemas()`, `describe_arguments()` and `execute()` (the `ToolSet` idea, like a TypeScript interface). `AgentTools` has those four, **plus** `needs_approval()`, so it goes into the agent with no change.

## 4. `__init__`: refuse mistakes at start
| Line | Meaning |
|---|---|
| `unknown = needs_approval - set(risky.names())` | set subtraction: names I asked to guard that are **not** in the risky registry |
| `raise ValueError(...)` | a typo such as `"create_tiket"` would mean "no approval needed" and nobody would notice, so the app stops at start |
| `set(safe.names()) & set(risky.names())` | `&` is the intersection: a name in **both** registries |
| `raise ValueError("a tool is in both registries")` | `_owner()` could not tell which one to run |
| `self._safe`, `self._risky`, `self._needs_approval` | kept for later; the `_` means "for this class only" |

`needs_approval` is a `frozenset`: a set that cannot be changed after it is created.

## 5. The methods
| Method | What it does |
|---|---|
| `names()` | `[*safe, *risky]` joins the two lists, like `[...a, ...b]`. The model gets one menu of four tools |
| `schemas()` | the same, for the tool descriptions the model reads |
| `needs_approval(name)` | `True` only for `create_ticket`. The pause step of task 5 asks this |
| `_owner(name)` | the risky registry if the name is there, **otherwise the safe one** |
| `describe_arguments(...)` | asks the owner what may be written to a log. The title and description of a ticket are not marked loggable, so a log shows only `<14 characters>` |
| `execute(...)` | finds the owner and hands over the same name, arguments and `ctx`; the owner validates the arguments, applies the timeout and turns errors into readable answers |

An unknown name such as `delete_everything` goes to the safe registry, which answers "unknown tool". `AgentTools` adds no logic of its own to `execute`, so the two paths cannot differ.

## 6. The one instance
```python
AGENT_TOOLS = AgentTools(safe_registry, risky_registry, RISKY_TOOLS)
```
Built once when the file is imported, like `module.exports = new AgentTools(...)`. A wrong wiring raises at that moment, not in the middle of a run.

## 7. One example from start to end
1. The model asks for `create_ticket`.
2. The agent asks `AGENT_TOOLS.needs_approval("create_ticket")` and gets `True`: step 2 of task 5 pauses here.
3. After approval it calls `AGENT_TOOLS.execute("create_ticket", {...}, ctx)`.
4. `_owner` picks the risky registry, which checks the arguments and runs the tool.
5. `/chat` never sees any of this, because it imports only the safe registry.

## 8. Checked
Tried in a throwaway copy, six tests in `tests/test_agent_tools.py` passed:
- `create_ticket` writes one ticket, for the right tenant only;
- a bad call (a too short title, or an extra argument such as `tenant_id`) writes nothing;
- `/chat`'s registry has no `create_ticket`;
- the agent's tool names are the safe ones plus `create_ticket`, and only that one needs approval;
- an unknown tool is refused;
- a name in both registries, or a "risky" name that is not risky, raises at start.

## 9. Limits
- The ticket system is a fake: a dict in memory, lost when the process stops.
- `_owner` reads `risky.names()` on every call. It builds a small list each time, which is fine for four tools.
- The approval itself is not here. This file only says **which** tool needs it; the pause is step 2.

## Quick check
1. Why are there two registries, and not one with a flag?
2. What does `__init__` refuse, and why at start and not later?
3. Where does an unknown tool name go, and what does it get back?
4. Why does `execute` add no logic of its own?
