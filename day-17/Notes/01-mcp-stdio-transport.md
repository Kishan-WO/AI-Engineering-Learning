# MCP stdio transport

Goes with `learning/2.transports-auth-and-security.md`, section 1.

From the official MCP specification `2026-07-28` and the Python SDK documentation, read on 7 Dec 2026. I have not run an MCP server yet, so the examples are illustrations.

## 1. What a transport is
MCP messages are JSON-RPC. The **transport** is how they travel between client and server.

| Transport | Where the server runs | How they talk |
|---|---|---|
| **stdio** | on the same computer, started by the client | the process's input and output pipes |
| Streamable HTTP | anywhere | HTTP requests |

## 2. The idea
Every program has three streams:

| Stream | Direction | In MCP |
|---|---|---|
| `stdin` | into the server | messages **from** the client |
| `stdout` | out of the server | messages **to** the client |
| `stderr` | out of the server | logs only |

```text
┌──────────── Host (for example a desktop AI app) ────────────┐
│  MCP client ── writes ──> stdin  ┌───────────────┐          │
│             <── reads ─── stdout │  MCP server   │ (child   │
│             <── logs ──── stderr │  process      │  process)│
└──────────────────────────────────┴───────────────┴──────────┘
```
No port, no network, no URL. The client **starts** the server, like running `node server.js` and talking to it through the terminal.

## 3. The rules
| Rule | Why |
|---|---|
| one message per line, no line breaks inside a message | the line break marks the end of a message |
| the server writes **only** MCP messages to `stdout` | anything else breaks the protocol |
| logs go to `stderr` | the client must not treat them as errors just because they are there |
| the client sends requests and notifications, not responses | the server does not send requests of its own |
| to cancel, the client sends `notifications/cancelled` with the request's id | the server must then stop sending for it |

## 4. The classic mistake
```python
print("searching...")          # goes to stdout -> corrupts the conversation
```
```python
logging.basicConfig(stream=sys.stderr)
logger.info("searching...")    # safe
```
The Python SDK says it redirects flushed `stdout` output to `stderr` while serving, but I should still log to `stderr` myself.

**For my project:** the app's JSON logging must be pointed at `stderr` in the MCP server.

## 5. What the messages look like
One line each (shown here on several lines only to read them).

Client to server:
```json
{"jsonrpc": "2.0", "id": 1, "method": "tools/call",
 "params": {"name": "search_docs", "arguments": {"query": "leave policy"},
            "_meta": {"io.modelcontextprotocol/protocolVersion": "2026-07-28",
                      "io.modelcontextprotocol/clientCapabilities": {}}}}
```
Server to client:
```json
{"jsonrpc": "2.0", "id": 1,
 "result": {"resultType": "complete",
            "content": [{"type": "text", "text": "Found 2 passages ..."}],
            "isError": false}}
```
The `id` connects an answer to its request.

## 6. Start and stop
```text
1. the client starts the server process
2. it may ask server/discover (what can you do?)
3. requests and answers go back and forth
4. to stop: the client closes stdin, waits, then forces the process to end if needed
```
The server should exit when `stdin` closes. If it ends unexpectedly, the client should start it again; requests that were running are lost.

**Older servers (`2025-11-25` and before)** start with an `initialize` handshake. A new client tries `server/discover` first and falls back to `initialize` if the server does not understand.

## 7. The Python SDK
Server:
```python
from mcp.server import MCPServer

mcp = MCPServer("Bookshop")

@mcp.tool()
def search_books(query: str) -> str:
    """Search the catalog by title or author."""
    return f"Found 3 books matching {query!r}."

if __name__ == "__main__":
    mcp.run()          # no argument means stdio
```
Client:
```python
from mcp import Client, StdioServerParameters

server = StdioServerParameters(command="uv", args=["run", "server.py"], env={"API_KEY": "..."})

async with Client(server) as client:
    result = await client.list_tools()
```
The server does **not** get my whole environment, only a few basic variables. Anything else, such as a database address, is passed with `env=`.

## 8. Security
- **No login protocol for stdio.** Credentials come from the environment.
- The server runs on my machine with my user's rights. Installing an unknown one is like running an unknown package.
- **For my multi-tenant app:** there is no token per request, so the server must be told which tenant it serves when it starts, and never take it from tool arguments.

## 9. When to use it
| Use stdio | Use Streamable HTTP |
|---|---|
| one user on one computer | many users, a shared server |
| a desktop AI app or an IDE | your product's remote service |
| local files and tools | login and tenants per request |

For Day 17: stdio first (tasks 2 and 3), then HTTP (task 4).

## Quick check
- Who starts the server in stdio?
- Why must the server never `print` normal text?
- How does the client match an answer to its request?
- Where do credentials come from, and why is that a problem for many tenants?
