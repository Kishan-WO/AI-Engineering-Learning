# Two different `tool` decorators: my registry and the MCP server

## What I asked
"The tool used here is a different tool from the one of Day 16?"
```python
@server.tool(description=inspect.getdoc(builtin.search_docs))
```

## The short answer
Yes. They are **two different decorators with the same name**.

| | Day 16 | Day 17 |
|---|---|---|
| written | `@registry.tool(...)` | `@server.tool(...)` |
| belongs to | my `ToolRegistry` class | `MCPServer` from the `mcp` package |
| written by | me | the MCP library |
| registers the function for | my `/chat` tool loop | MCP clients (a desktop app, an IDE, my own client) |
| an undeclared argument | refused | silently ignored (I tried it) |

Like two apps that each have their own `app.get()`: the same word on a different object.

## What the line does
```python
@server.tool(description=inspect.getdoc(builtin.search_docs))
async def search_docs(query: ..., max_results: ... = 5):
```
| Part | Meaning |
|---|---|
| `@server.tool(...)` | publish this function as an **MCP** tool |
| `builtin.search_docs` | my Day 16 function (not run here) |
| `inspect.getdoc(...)` | reads its **docstring** |
| `description=...` | use that text as the MCP tool's description |

So the line borrows **only the description**, so that I do not write it twice and let the two drift apart.

## Where the Day 16 tool is really used
Inside the function:
```python
outcome = await registry.execute(
    "search_docs", {"query": query, "max_results": max_results}, get_context()
)
if not outcome.ok:
    raise ToolError(f"{outcome.error}: {outcome.hint}")
```
This runs the Day 16 tool with its checks, timeout and safe errors. A failure becomes an MCP tool error.

## The flow
```text
MCP client
   │  tools/call "search_docs"
   v
server.tool function        <- Day 17: the MCP front door
   │  registry.execute(...)
   v
registry.tool function      <- Day 16: the real work
   │  find_chunks(tenant_id=ctx.tenant_id, ...)
   v
database
```
The MCP function is a thin **adapter**: MCP on one side, my registry on the other.

## What is still written twice
The description is shared. The argument rules (`min_length=2`, `max_length=500`, `ge=1`, `le=8`) are typed again, because the MCP library builds its schema from the parameters of **its** function. If I change a limit in Day 16, I must change it here too.

## `get_document` is different
It never existed in my registry. It is new in the MCP server and calls `document_service` itself, with the tenant from `get_context()`.

## Where the tenant comes from
`build_server(get_context)` receives a **function**, and each tool calls it to learn whose documents to use. Over stdio, `build_server_stdio(ctx)` passes a function that always returns the one context made at start (`MCP_TENANT_ID`). Neither tool has a tenant argument.

Code: [server.py, lines 56-75](../../../ai-service/src/ai_service/mcp_server/server.py#L56-L75) (the MCP side), [registry.py, line 70](../../../ai-service/src/ai_service/services/tools/registry.py#L70) (my decorator). The server file is on the `day-17` branch.

## Quick check
- Which object owns each `tool` decorator?
- What does `inspect.getdoc(builtin.search_docs)` take from Day 16, and what does it not take?
- Which line runs my Day 16 tool?
- Why must a changed limit be edited in two places?
