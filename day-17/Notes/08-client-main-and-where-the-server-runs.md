# My MCP client: `main()`, and where the server runs

Goes with `Notes/07-client-request-and-answer.md` and `Notes/01-mcp-stdio-transport.md`.

## Part 1: `main()`

### What I asked
To explain `main()` of `scripts/mcp_client.py`.

It does four things: **read the command**, **start the server**, **ask it questions**, **shut it down**.

```python
parser.add_argument("tenant_id")                      # required, by position
parser.add_argument("--document", help="...")         # optional, takes a value
parser.add_argument("--search", help="...")           # optional, takes a value
parser.add_argument("--show", action="store_true")    # a switch: present = True
```
`argparse` reads the command line, like `process.argv` with checks and a `--help` page.

```python
sys.stdout.reconfigure(encoding="utf-8", errors="replace")
```
Lets the Windows terminal print Hindi and symbols instead of crashing.

```python
client = MCPClient(args.tenant_id, show=args.show)   # starts the server
try:
    ...
finally:
    client.close()                                   # runs even after an error
```

| Request | Question | Answer from my server |
|---|---|---|
| `server/discover` | what can you do? | tools, resources, prompts |
| `tools/list` | which tools? | `search_docs`, `get_document` |
| `resources/templates/list` | which resource shapes? | `docs://{doc_id}` |
| `prompts/list` | which prompts? | `summarise_topic` |

These need no database and no AI call.

| Flag | What it calls | Needs |
|---|---|---|
| `--search` | the `search_docs` tool | the database and Jina (tokens) |
| `--document` | the `get_document` tool and the `docs://` resource | the database |

A tool is called by name and arguments; a resource is read by its address. `describe` then prints a protocol error, a tool error or the result.

**A weak spot:** the first four lines take `["result"]` directly. An `error` answer would show as a confusing `KeyError: 'result'`.

## Part 2: where does the server run?

### What I asked
"The client creates the server as a subprocess. What if the client is in **another app** and calls tools in my server's process?"

### The answer
It depends on the **transport**. The tools stay the same; only how the messages travel changes.

**stdio** (what I built): the client **starts** the server.
```text
┌── same computer ───────────────────────────┐
│  client app ──starts──> server process     │
│             <──pipes──>                    │
└────────────────────────────────────────────┘
two client apps = two separate server processes
```
"Another app" is already possible here: `mcp_client.py` is a separate program, and a desktop AI app can do the same from its settings, by being told the command to run. It still has to be on the **same computer**, and each app gets its **own** copy of the server.

**Streamable HTTP**: the server **runs by itself** and clients connect to its address.
```text
   app A (laptop) ──┐
   app B (server) ──┼── HTTP ──> one running MCP server ──> database
   my /chat       ──┘            http://host:port/mcp
```
This is what I need when the client app is somewhere else, or many apps share one server. It is plan task 4.

| | stdio | Streamable HTTP |
|---|---|---|
| who starts the server | the client | me (or my deployment) |
| connection | pipes | a URL |
| other computer | no | yes |
| one server for many apps | no | yes |
| who is calling | fixed by `MCP_TENANT_ID` at start | a token on **every request** |
| security work | little | login, `Origin` check, network |

### I tried it with a toy server
A server was started by itself, then two separate client programs called it:
```text
client 1: client pid 3644  | answered by server {'server_pid': 26784}
client 2: client pid 13832 | answered by server {'server_pid': 26784}
server still running after both clients: True
```
The two clients had different process ids and got the **same** server process. This was a throwaway server with one tool, not my project's server.

```python
# server
mcp.run(transport="streamable-http", host="127.0.0.1", port=8765)

# client, in another program
async with Client("http://127.0.0.1:8765/mcp") as client:
    result = await client.call_tool("who", {})
```

### What changes in my server for HTTP
| Today | For HTTP |
|---|---|
| one tenant for the whole process | the tenant must come from **each request's token** |
| `build_server_stdio(ctx)`: one context for every call | `build_server(get_context)`: the context is made per request |
| `run_stdio_async()` | an HTTP app, mounted or run on its own |
| no login | a bearer token check |

The tools, the resource and the prompt can stay. The tenant handling must change: one fixed tenant behind a shared URL would give every caller the same organisation's documents.

## Quick check
- In stdio, who starts the server?
- Can a desktop app use a stdio server, and where must it run?
- When do I need Streamable HTTP?
- Why can `MCP_TENANT_ID` not work for a shared HTTP server?
