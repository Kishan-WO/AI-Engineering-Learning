# My MCP client: `request`, one question and its answer

Goes with `Notes/06-client-process-and-daemon-thread.md`. The code is `scripts/mcp_client.py` (plan task 5).

## What I asked
To explain the `request` method.

## The short answer
It is like `fetch`, but over pipes instead of HTTP: **write one line to the server, then wait for the line with the same id**.

## 1. Build the message
```python
self._next_id += 1                    # 1, 2, 3, ... like an order number
meta = {
    "io.modelcontextprotocol/protocolVersion": PROTOCOL_VERSION,
    "io.modelcontextprotocol/clientCapabilities": {},
    "io.modelcontextprotocol/clientInfo": {"name": "my-mcp-client", "version": "0.1"},
}
message = {
    "jsonrpc": "2.0",
    "id": self._next_id,
    "method": method,                              # for example "tools/call"
    "params": {**(params or {}), "_meta": meta},
}
```
- `_meta` says who I am and which rules I speak. There is no handshake or session, so it goes with **every** request, like headers.
- `{}` for capabilities means my client offers no extra features.
- `{**(params or {}), "_meta": meta}` is JavaScript's `{ ...(params ?? {}), _meta: meta }`.

## 2. Send it
```python
line = json.dumps(message, ensure_ascii=False)   # like JSON.stringify
self._process.stdin.write(line + "\n")
self._process.stdin.flush()
```
| Code | Why |
|---|---|
| `ensure_ascii=False` | Hindi and other text stays readable |
| `+ "\n"` | one message per line; the line break ends it |
| `flush()` | without it the text can stay in a buffer, and both sides wait for each other |

## 3. Wait for the answer
```python
while True:
    try:
        received = self._lines.get(timeout=TIMEOUT_SECONDS)   # from the reader thread
    except queue.Empty:
        raise TimeoutError(f"no answer to {method}") from None
    if not received:
        raise RuntimeError("the server stopped (is the tenant id right?)")
    answer = json.loads(received)                 # like JSON.parse
    if answer.get("id") == self._next_id:
        return answer
```
**Why a loop:** the server may send other messages first, such as notifications. They have no matching id, so they are skipped. `.get("id")` gives `None` instead of failing when there is no id.

## 4. One call from start to end
```text
client.request("tools/list")

-->  {"jsonrpc":"2.0","id":2,"method":"tools/list","params":{"_meta":{...}}}
<--  {"jsonrpc":"2.0","id":2,"result":{"tools":[...]}}

id 2 == 2  ->  return it
```
(Shortened.)

## 5. How it ends
| What happens | Result |
|---|---|
| a line with my id | returned |
| the server closed (`""` from the reader) | `RuntimeError` |
| silence for 60 seconds | `TimeoutError` |

A returned answer can still hold an `error`, or a result with `isError`. `request` does not judge that; `describe` does.

## 6. Limits
- The 60 seconds start again after **each** line, so a server that keeps sending notifications could keep the client waiting longer.
- One request at a time. Several at once would need the answers stored by id.

## Quick check
- Why does every request carry `_meta`?
- What can go wrong without `flush()`?
- Why is there a loop around `get`?
- Does a returned answer mean success?
