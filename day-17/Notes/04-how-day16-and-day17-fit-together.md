# How the registry, the built-in tools, the loop and the MCP server fit together

## What I asked
How are Day 16's `registry`, `builtin` and `loop` and Day 17's MCP server integrated?

## The short answer
There is **one set of tools** and **two ways in**. `/chat` reaches them through my loop. Other apps reach them through the MCP server. The MCP server does **not** use the loop.

```text
        WAY 1 (Day 16)                         WAY 2 (Day 17)

   POST /chat, use_tools                 an MCP client (desktop app, IDE)
          │                                     │  tools/call
          v                                     v
     api/v1/chat.py                      mcp_server/server.py
          │ builds ToolContext                  │ holds a ToolContext
          v                                     │
     tools/loop.py  <──> the model              │   (the client's model decides)
          │                                     │
          └──────────────┬──────────────────────┘
                         v
              registry.execute(name, args, ctx)       tools/registry.py
                         v
              search_docs and others                  tools/builtin.py
                         v
              find_chunks(tenant_id=ctx.tenant_id)
                         v
                     database
```

## The four parts
| File | Its job | Knows about the model? | Knows about MCP? |
|---|---|---|---|
| `tools/registry.py` | the **machine**: register, validate, time out, safe errors | no | no |
| `tools/builtin.py` | the **tools** themselves, and `ToolContext` | no | no |
| `tools/loop.py` | asks the model, runs what it asks, repeats | **yes** | no |
| `mcp_server/server.py` | publishes tools to other apps | no | **yes** |

## Who imports whom
```text
registry.py   imports nothing from the other three
builtin.py    imports registry.py        (creates `registry` and adds three tools to it)
loop.py       imports registry.py        (the registry is passed in as an argument)
chat.py       imports builtin.py and loop.py
server.py     imports builtin.py         (the same `registry` object and `ToolContext`)
```
The arrows point one way. The tools do not know who calls them.

## Step 1: the tools are registered when the file is imported
```python
# builtin.py
registry = ToolRegistry()

@registry.tool(timeout=30, loggable=("max_results",))
async def search_docs(query, ctx: ToolContext, max_results=5): ...
```
After the import, `registry` holds `search_docs`, `get_current_time` and `get_exchange_rate`.

## Step 2a: how `/chat` uses it
```python
# chat.py
tool_context = ToolContext(tenant_id=user.tenant_id, ...)     # from the login
outcome = await run_tool_loop(client, llm_request, tool_registry, tool_context, ...)
events = replay(outcome)
```
```python
# loop.py
schemas = tuple(registry.schemas())                           # the menu for the model
...
return await registry.execute(call.name, call.arguments, ctx) # run what it asked
```

## Step 2b: how the MCP server uses it
```python
# server.py
ctx = ToolContext(tenant_id=tenant_id, ...)      # tenant from MCP_TENANT_ID
server = build_server_stdio(ctx)                 # get_context() will return this ctx

@server.tool(description=inspect.getdoc(builtin.search_docs))
async def search_docs(query, max_results=5):
    outcome = await registry.execute("search_docs", {...}, get_context())
```

## What is shared and what is not
| | `/chat` | MCP server |
|---|---|---|
| the real tool code | shared | shared |
| validation, timeout, safe errors | shared | shared, for `search_docs` |
| `ToolContext` | built per request, from the login | built once at start, from `MCP_TENANT_ID` |
| which model decides | mine, through `loop.py` | the client's model |
| tools offered | `search_docs`, `get_current_time`, `get_exchange_rate` | `search_docs`, `get_document` |
| round limit | `CHAT_TOOL_MAX_ROUNDS` | none: the client controls its own loop |
| logging of each call | the loop's decision and tool lines | the registry's warnings and the server's logs only |

- `get_document` exists **only** in the MCP server and calls `document_service` itself.
- The time and exchange rate tools are **not** published over MCP.

## One request, followed through
"What does our leave policy say?"

| Way 1 | Way 2 |
|---|---|
| `/chat` checks the login | the app starts the server with a tenant |
| the loop sends the tool schemas to my model | the app asks `tools/list` |
| the model asks for `search_docs` | the app's model asks for `search_docs` |
| `registry.execute` | the server function calls `registry.execute` |
| the result goes back to my model | the result goes back to the app |
| my model writes the answer | the app's model writes the answer |

## What comes later (task 6)
`/chat` should take its tools from the MCP server instead of the registry:
```text
chat.py -> loop.py -> something like a registry -> MCP client -> MCP server -> registry -> builtin
```
The loop uses four things of the registry: `schemas()`, `execute()`, `names()` and `describe_arguments()`. An object backed by an MCP client that offers the same four could be passed to the loop without changing it. This is a design idea; I have not built or tried it. The tenant must still come from the login, which an MCP server started with one fixed tenant cannot do for many users, so this needs the HTTP transport with a token (task 4).

## Quick check
- Which of the four files talks to the model?
- Which function do both ways call to run a tool?
- Where does the tenant come from in each way?
- Why does the MCP server not need the loop?
