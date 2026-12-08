# Connecting my MCP server to Claude Code (task 2)

Done on 8 Dec 2026.

## What I asked
Which app should I connect my server to, and how?

## 1. Why this test matters
In the Inspector **I** chose which tool to call. In Claude Code a **model** decides when to call a tool and what arguments to send. My server code did not change.

```text
I type a question
      |
Claude Code (MCP client)  --stdio-->  my server (subprocess)  -->  Postgres
      |
the model reads the tool results and answers
```

## 2. Steps
Docker Desktop must be running.

```powershell
cd C:\Projects\ai-eng\ai-service
```
```powershell
claude mcp add --env MCP_TENANT_ID=<tenant-id> --transport stdio ai-service-docs -- C:/Projects/ai-eng/ai-service/.venv/Scripts/python.exe -m ai_service.mcp_server.server
```
```powershell
$env:MCP_TIMEOUT = "60000"; claude
```
Inside, `/mcp` lists the server. When I finished (after `/exit`):
```powershell
claude mcp remove ai-service-docs
```

| Part of the command | Meaning |
|---|---|
| `--env` | the tenant; over stdio this replaces a login |
| `--transport stdio` | the app starts my server and talks through stdin and stdout |
| after `--` | the command that starts the server |
| `MCP_TIMEOUT` | wait longer, because my server starts slowly (about 13 s when I measured it) |

The server was saved in my own config for this project only, so nothing went into git.

## 3. What happened

| I did | What the model did |
|---|---|
| asked how to enable CORS in FastAPI | `search_docs` twice, with queries it wrote itself |
| asked to open the first result | `get_document` with the right id (CORS page, not cut) |
| ran the `summarise_topic` prompt for CORS | followed the template: searched, then also opened "Advanced Middleware" on its own |
| wrote `@ai-service-docs:docs://<id>` | summarised that document with no tool call |

## 4. Things I noticed

**It tried to call the prompt as a tool.**
```text
Error: No such tool available: mcp__ai-service-docs__summarise_topic
```
It then followed the template text and carried on.

| | Who starts it |
|---|---|
| Tool | the model |
| Resource | the user or the app attaches it |
| Prompt | the user picks it |

**My limit held.**
```text
search_docs  {"query": "CORS", "max_results": 10}
-> max_results: Input should be less than or equal to 8
```
It retried with 8 and got results. The server must check arguments; the model can send anything.

**It mixed two sources.** For the first question it used my documents and also searched my project code, because the app can read both. To test only the server I should say "use only ai-service-docs".

**The error repeats the input.** The refusal message carried the rejected value back. Harmless for a number, but I must remember it if an argument could hold something sensitive.

## 5. Safety
- What the tools return goes to the model's provider. I used a tenant that holds only documentation pages.
- Searches also use embedding tokens.
- The tenant comes from my settings, never from the model.

## 6. Limits of this test
- One short session on my own computer, one tenant.
- I did not check the answers line by line against the documents.
- I did not try it in VS Code.

## Quick check
- Who decided to call `search_docs`?
- Why did `summarise_topic` fail as a tool call?
- What happened with `max_results: 10`?
- Why did the answer include my project code?
