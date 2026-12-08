# Day 17: MCP (Model Context Protocol)

**Build target (from the plan):** an MCP server wrapping document search, and a minimal MCP client. Learn 2.5 h, build 5 h, notes 0.5 h (MCP against plain tool calling).

The two `learning/` notes and `Notes/01` and `Notes/02` were written **before** the build, from the plan and the official MCP pages read on 7 Dec 2026. The later notes come from building it.

| Note | What it covers |
|---|---|
| `learning/1.architecture-and-primitives.md` | why MCP, host/client/server, messages, tools, resources, prompts, client features |
| `learning/2.transports-auth-and-security.md` | stdio, Streamable HTTP, authorisation, security, the Python SDK |
| `Notes/01-mcp-stdio-transport.md` | the stdio transport in detail: streams, rules, messages, start and stop, security |
| `Notes/02-streamable-http-and-authorisation.md` | the HTTP transport, the `Origin` check, OAuth 2.1 and what reusing my JWT leaves out |
| `Notes/03-two-tool-decorators.md` | `@registry.tool` of Day 16 against `@server.tool` of the MCP server, and how one calls the other |
| `Notes/04-how-day16-and-day17-fit-together.md` | the registry, the built-in tools, the loop and the MCP server: one set of tools, two ways in |
| `Notes/05-resources-and-prompts.md` | what resources and prompts are, who uses them, and mine line by line |
| `Notes/06-client-process-and-daemon-thread.md` | how my client starts the server, why it reads on a thread, and what `daemon=True` does |
| `Notes/07-client-request-and-answer.md` | the `request` method: the message, sending it, waiting for the matching id, and its limits |
| `Notes/08-client-main-and-where-the-server-runs.md` | `main()` of the client, and stdio against HTTP when the client is another app |
| `Notes/09-connecting-the-mcp-inspector.md` | how I connected the Inspector: Node update, settings file, checks and the timeout problem |
| `Notes/10-connecting-claude-code-over-stdio.md` | how I connected Claude Code, what the model called and what I noticed |
| `Notes/11-mcp-over-http-with-a-token.md` | the HTTP server: a token per user, how to run it, tests and limits |
| `Notes/12-mcp-tools-line-by-line.md` | `mcp_tools.py` of task 6, every line: the connection, the four methods and the errors |
| `Notes/13-connecting-chat-to-the-mcp-server.md` | task 6 step by step: the adapter, the interface, the switch, and one request from start to end |
| `Notes/14-mcp-vs-plain-tool-calling.md` | the difference, a comparison from my project, and when to use which |

## Tasks (from the plan)
| # | Task | State on 8 Dec 2026 | Note |
|---|---|---|---|
| 1 | An MCP server with `search_docs` and `get_document` tools, a `docs://{doc_id}` resource and a `summarise_topic` prompt | done | 04, 05 |
| 2 | Run it over stdio and connect a real MCP client | done, with Claude Code | 10 |
| 3 | Test with the MCP Inspector | done | 09 |
| 4 | Serve it over Streamable HTTP, protected by a token, reusing the `ai-service` tenant login | done | 11 |
| 5 | A minimal MCP client in Python, without a framework | done, over stdio | 06, 07, 08 |
| 6 | `/chat` uses my MCP server as its tool source | done behind `CHAT_TOOLS_SOURCE=mcp`, for the two document tools (commit `65d7b80`) | 12, 13 |
| notes | MCP against plain tool calling | done | 14 |

## Check these before building
| Point | Detail |
|---|---|
| **The protocol changed** | revision `2026-07-28` removed the `initialize` handshake and sessions, which many tutorials (and the plan's "lifecycle") describe |
| **The SDK changed** | the official Python SDK is at 2.x; `FastMCP` is now `MCPServer` |
| **Node is too old for the Inspector** | it asks for `^22.23.4 \|\| ^24.22.1 \|\| >=26.12.1`; my PC has `v24.12.0` |
| `mcp` package | not in my project yet |
| Task 5 "without a framework" | decide whether the SDK's `Client` counts; writing the JSON-RPC messages myself over stdio shows the protocol better |

## What Day 16 already gives me
- A **registry** (`services/tools/registry.py`) with Pydantic argument checks, timeouts and readable errors.
- `search_docs` with a `ToolContext`: the tenant comes from the login, never from the model.
- A tool loop for `/chat` behind `use_tools`.
- JWT login that gives each request a tenant (`get_current_user`).
