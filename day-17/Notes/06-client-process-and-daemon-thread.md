# My MCP client: starting the server, the reading thread and `daemon=True`

Goes with `Notes/01-mcp-stdio-transport.md`. The code is the client of plan task 5 (`scripts/mcp_client.py`).

## What I asked
To explain `__init__` and `_read` of the client, and `daemon=True` again.

## 1. The constructor does two things
It **starts the server** and **sets up a listener** for its answers.

```python
def __init__(self, tenant_id: str, *, show: bool) -> None:
```
The `*` means `show` must be written by name: `MCPClient(tid, show=True)`.

### Starting the server
```python
self._process = subprocess.Popen(
    SERVER,
    stdin=subprocess.PIPE,
    stdout=subprocess.PIPE,
    stderr=subprocess.DEVNULL if not show else None,
    env={**os.environ, "MCP_TENANT_ID": tenant_id},
    encoding="utf-8",
)
```
| Argument | Meaning |
|---|---|
| `SERVER` | the command: `python -m ai_service.mcp_server.server` |
| `stdin=PIPE` | I can write to the server |
| `stdout=PIPE` | I can read its answers |
| `stderr=...` | its logs: thrown away, or shown when `show` is on (`None` means "do not capture") |
| `env={...}` | my environment plus the tenant, like `{ ...process.env, MCP_TENANT_ID }` |
| `encoding="utf-8"` | text, not raw bytes |

In Node this is `spawn(...)` from `child_process`.

## 2. The reading thread
**The problem:** reading a line waits until one arrives. A silent server would hang my program.

```python
self._lines: queue.Queue[str] = queue.Queue()
threading.Thread(target=self._read, daemon=True).start()

def _read(self) -> None:
    assert self._process.stdout is not None
    for line in self._process.stdout:
        self._lines.put(line)
    self._lines.put("")        # the server closed its output
```
- `target=self._read` passes the function without calling it.
- The queue is a safe mailbox between the two threads.
- The last `""` is a signal: a real line always ends with `\n`, so an empty string means "the server is gone".

```text
reader thread                          main code
waits for a line ──> puts in queue ──> get(timeout=60)
                                        ├─ a line   -> use it
                                        ├─ ""       -> "the server stopped"
                                        └─ nothing  -> TimeoutError
```
Reading a line has no timeout of its own, but `queue.get(timeout=...)` does. That is why there is a thread.

## 3. `daemon=True`
**"Do not keep the program alive just for this thread."**

| Thread | When the main code finishes |
|---|---|
| normal (`daemon=False`, the default) | Python **waits** for the thread |
| daemon (`daemon=True`) | Python does **not** wait; the thread is stopped |

A normal thread is a customer still eating: the restaurant cannot close. A daemon thread is the background music: when the last customer leaves, it is switched off in the middle of a song.

### I ran it
```python
import threading, time

def wait_forever():
    while True:
        time.sleep(1)

threading.Thread(target=wait_forever, daemon=True).start()
print("done", flush=True)
```
| Setting | What happened |
|---|---|
| `daemon=True` | printed `done` and exited (exit code 0) |
| `daemon=False` | printed `done` and kept running; it was stopped after 6 seconds (exit code 124) |

### Why my client needs it
The reader loop ends only when the server closes its output. If the server is stuck, or my code fails before `close()`, a normal thread would leave my terminal hanging.

The Node.js idea nearest to it is `timer.unref()`.

### One caution
A daemon thread is stopped **suddenly**, without cleaning up.

| Fine for a daemon | Wrong for a daemon |
|---|---|
| reading lines | writing a file |
| a heartbeat | saving to a database |
| watching for changes | sending a payment |

## Quick check
- What does `Popen` do here, and how does the server learn its tenant?
- Why is there a queue between the thread and `request`?
- What does the empty string in the queue mean?
- What would happen to my terminal with `daemon=False` and a stuck server?
