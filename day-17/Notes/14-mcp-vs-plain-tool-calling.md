# MCP against plain tool calling

Written on 8 Dec 2026, after building both.

## What I asked
What is the difference between MCP and plain tool calling, and when should I use which?

## 1. The short answer
They are not rivals. **Tool calling** is how a model asks for something to be done. **MCP** is how an application finds and runs tools that live somewhere else.

```text
tool calling:   model <---> my app           "please run search_docs with this query"
MCP:            my app <---> tool server     "which tools do you have?" "run this one"
```
The model never speaks MCP. In my `/chat`, the model sees the same kind of tool description in both modes.

Node picture: tool calling is the model asking my code to call a function. MCP is moving that function behind a standard API that any client understands.

## 2. The same question in both modes
```text
local:  model -> loop -> registry.execute ---------------------------> search
mcp:    model -> loop -> McpTools.execute -> HTTP -> MCP server -----> registry.execute -> search
```
The loop and the model did not change. Only the part that runs the tool changed.

## 3. Compared in my project

| | Plain tool calling | Through MCP |
|---|---|---|
| Where the tool code runs | inside the API process | in a second process |
| Who can use the tool | only my app | any MCP client: I connected the Inspector and Claude Code |
| How the app learns the tools | `registry.schemas()`, known when it starts | `tools/list`, asked at run time |
| How a call is made | a function call | a `tools/call` message over HTTP or stdio |
| How the tenant gets there | a `ctx` argument | a token that the server checks |
| Things to run | 1 | 2 |
| New ways to fail | none | server down, bad token, timeout |
| Changing a tool | redeploy the app | redeploy the server only, if names and arguments stay compatible |
| Code I had to add | the registry and the loop | the server, token checks and an adapter (`McpTools`) |

## 4. What I measured
Two real questions through `/chat` in `mcp` mode:

| Action | Time |
|---|---|
| connect and list the tools, first time | 175 ms |
| connect and list the tools, second time | 21 ms |
| `search_docs`, first call | 5480 ms |
| `search_docs`, later call | 611 ms |
| `get_document` | 46 ms |

The search times are mostly the search itself. I did **not** run the same questions in `local` mode, so I cannot say how much time MCP adds.

## 5. When I would use which
| Situation | Choice |
|---|---|
| one app, its own tools | plain tool calling |
| other apps or teams need the same tools | MCP |
| I want to use tools that someone else published | MCP |
| speed and few moving parts matter | plain tool calling |
| the tools need a different language, machine or release cycle | MCP |

For my service today, plain tool calling is enough for `/chat`, so `local` stays the default. The MCP server is useful because **other** clients can reach my documents.

## 6. What MCP does not do for me
- It does not make the model choose tools better. The names and descriptions still decide that.
- It does not run the loop. My app, or the client's app, still does.
- It does not give me permissions or tenant rules for free. I wrote the token check and the tenant filter myself.
- A tool server I did not write is not trusted code: its descriptions and results reach my model. That is why `McpTools` accepts only the two names it expects. This limits which tools are used, but not what their text says.

## 7. Limits of what I built
- A new connection for every tool call.
- Only `search_docs` and `get_document` go through MCP. Time and exchange rate stay local, so "use my MCP server instead of the registry" is true for the document tools only.
- Server and API are on the same machine (`127.0.0.1`).

## Quick check
1. Does the model know whether a tool runs locally or through MCP?
2. Give one reason to choose plain tool calling and one to choose MCP.
3. Where does the tenant come from in each mode?
4. Why is a third-party MCP server a risk even if I accept only known tool names?
