# Connecting the MCP Inspector to my server (task 3)

Done on 8 Dec 2026.

## 1. What the Inspector is
A tool for testing an MCP server without any AI app. I can list tools, resources and prompts, call them and see the answers. In the Express world it is my Postman.

It **starts my server itself** (stdio), the same way my own client does.

## 2. Update Node first
The Inspector (version 2.18.0) needs Node `^22.23.4 || ^24.22.1 || >=26.12.1`. I had `v24.12.0`, installed with winget.

```powershell
winget upgrade --id OpenJS.NodeJS.24
```
Then in a **new** terminal `node --version` gave `v24.22.3`.

## 3. The settings file
`ai-service/.eval-cache/day17/inspector.json` (git ignores this folder, so it stays on my PC):

```json
{
  "mcpServers": {
    "ai-service-docs": {
      "type": "stdio",
      "command": "C:/Projects/ai-eng/ai-service/.venv/Scripts/python.exe",
      "args": ["-m", "ai_service.mcp_server.server"],
      "cwd": "C:/Projects/ai-eng/ai-service",
      "env": { "MCP_TENANT_ID": "<the id of the tenant to serve>" },
      "connectionTimeout": 60000
    }
  }
}
```
| Key | Meaning |
|---|---|
| `command`, `args` | how to start my server |
| `cwd` | the folder to start it in |
| `env` | the tenant; over stdio this replaces a login |
| `connectionTimeout` | wait up to 60 seconds |

Forward slashes work on Windows and avoid escaping. A single backslash made the JSON invalid.

The tenant id comes from the database:
```powershell
docker exec ai-service-postgres psql -U postgres -d ai_service -At -c "select id from tenants where name='Day 11 Corpus'"
```

## 4. Start it
Docker must be running (the database).
```powershell
npx @modelcontextprotocol/inspector --config C:/Projects/ai-eng/ai-service/.eval-cache/day17/inspector.json --server ai-service-docs
```
Then open the address it prints (it carries a token) and connect.

If an older Inspector is still running, stop it with `Ctrl+C` first.

## 5. What to try
| Where | Do | Expect |
|---|---|---|
| Tools | list | `search_docs`, `get_document` |
| Tools | `get_document` with `abc` | refused: not a valid UUID |
| Resources | read `docs://<a document id>` | the title and text |
| Prompts | `summarise_topic` with `CORS` | the template text |
| Tools | `search_docs` | works, and calls the embedding service (tokens) |

I tried it in the web page.

## 6. The same checks on the command line
```powershell
npx @modelcontextprotocol/inspector --cli --config C:/Projects/ai-eng/ai-service/.eval-cache/day17/inspector.json --server ai-service-docs --method tools/list
```
Other methods: `prompts/get --prompt-name summarise_topic --prompt-args topic=CORS`, `tools/call --tool-name get_document --tool-arg document_id=abc`, `resources/read --uri docs://<id>`.

What the command line showed for my server:
| Check | Result |
|---|---|
| tools list | `search_docs`, `get_document` |
| resource templates | `docs://{doc_id}` |
| read the CORS page as a resource | title and text came back |
| prompt `summarise_topic` | the template text |
| `get_document` with `abc` | `isError: true`, "Input should be a valid UUID" |

## 7. Problem I met: the connection timed out
```text
Connection timed out after 15000 ms.
```
My server took about **13 seconds** to start, close to the Inspector's default limit of 15 seconds. `connectionTimeout: 60000` (or `--connect-timeout 60000` on the command line) solved it.

**Still open:** why the start is slow. My guess is that the server imports `ai_service.api.deps`, which loads much of the app. I have not measured it. A desktop AI app may also give up on a slow server.

## 8. Safety
- The Inspector can store `env` values in the system keychain, according to its own warning. My file holds only a tenant id, no keys.
- The server reads its keys from `ai-service/.env`; they are not in this file.
- It listens on my own computer only; the printed link has a token, so I do not share it.

## Quick check
- Who starts the server, me or the Inspector?
- What does `env` replace in stdio?
- Why did the first connection fail?
- Why is the settings file kept out of git?
