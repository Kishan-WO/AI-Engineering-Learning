# MCP over HTTP with a token per user (task 4)

Done on 8 Dec 2026.

## What I asked
How do I run my MCP server so that another application can call it, and each user sees only their own documents?

## 1. The change in one picture
```text
stdio:  one process = one tenant      tenant from MCP_TENANT_ID at start
HTTP:   one process = many users      tenant from the token of EACH request
```
```text
POST /mcp  +  Authorization: Bearer <MCP token>
      |
McpTokenVerifier.verify_token      bad token -> 401
      |
the tool runs and calls get_context()
      |
get_context_http reads the tenant of THIS request
      |
database query filtered by that tenant
```
In Express words: auth middleware sets `req.user`, and every handler uses it.

## 2. The files
| File | Job |
|---|---|
| `mcp_server/auth.py` | creates and checks MCP tokens |
| `mcp_server/server.py` | the tools, resource and prompt, shared by both transports |
| `mcp_server/http_server.py` | runs the HTTP server on `127.0.0.1:8765` |
| `scripts/mcp_token.py` | prints a token for one user |
| `tests/test_mcp_http.py` | token and tenant tests |

Names ending in `_stdio` or `_http` belong to one transport only. Names without an ending are shared.

## 3. The idea that made it small
`build_server` now takes a **function**, not a fixed context:
```python
def build_server(get_context: Callable[[], ToolContext], **options):
```
| Transport | What the function returns |
|---|---|
| stdio | always the same context |
| HTTP | a new context from the token of the current request |

The function is called **inside** each tool. Calling it once at start would give everyone the same tenant.

## 4. MCP has its own token
| | Login token (API) | MCP token |
|---|---|---|
| claims | `sub`, `tenant_id`, `iat`, `exp` | the same plus `aud` (the MCP address) |
| lifetime | 24 hours by default | 8 hours |
| accepted by the API | yes | no |
| accepted by MCP | no | yes |
| signing key | `SECRET_KEY` | `SECRET_KEY` (I chose to keep one key) |

`aud` means "this token is for that server only". A leaked MCP token cannot upload or delete through the API.

What `verify_token` checks, in order: signature, expiry, audience, the required claims, and in the database that the user exists and really belongs to the tenant in the token. Any failure gives 401 without a reason.

## 5. How to run it
Docker must be running.

Terminal 1:
```powershell
uv run python -m ai_service.mcp_server.http_server
```
Terminal 2 (the token goes into a variable and is not printed):
```powershell
$env:MCP_TOKEN = uv run python scripts/mcp_token.py <email>
```
```powershell
npx @modelcontextprotocol/inspector --cli --transport http --server-url http://127.0.0.1:8765/mcp --header "Authorization: Bearer $env:MCP_TOKEN" --method tools/list
```
`Ctrl+C` stops the server.

## 6. What I saw with my real data
| Check | Result |
|---|---|
| `tools/list` with a token | `search_docs`, `get_document` |
| `get_document` on the CORS page | full text, 5,126 characters, not cut |
| no token, and a wrong token | 401 |

I set no `MCP_TENANT_ID`. The tenant came from the token.

## 7. Tests
`tests/test_mcp_http.py` (7 tests) runs the HTTP app in memory with two made-up tenants:
- refused: no token, nonsense, wrong signature, expired, the API's login token, another audience, another tenant than the user's, unknown user
- a foreign `Host` header gets 421
- the API refuses an MCP token
- each user reads only their own documents, also with many requests at once, with both the new and the older protocol style
- the resource and `search_docs` use the tenant of the token

**Do the tests really catch mistakes?** I broke the code on purpose in a copy:

| Break | Result |
|---|---|
| audience not checked | 1 test failed |
| token's tenant not compared with the user | 1 test failed |
| first caller's tenant reused for everyone | 4 tests failed |

The full suite had 1303 passing tests.

## 8. Settings that matter
| Setting | Why |
|---|---|
| `host="127.0.0.1"` | reachable from my computer only; also refuses foreign `Host` headers |
| `stateless_http=True` | nothing is kept between requests, so one caller's state cannot reach the next |
| `validate_token_resource=True` | the library also checks the audience |

## 9. Limits
- No OAuth login flow: I put the token into the header myself. The "issuer" address in the settings is only a placeholder.
- No HTTPS, so it must stay on my own computer.
- A token cannot be cancelled before it expires (deleting the user does stop it).
- No rate limit and no per-call log of who used which tool.
- `scripts/mcp_token.py` asks for no password. It is a developer tool.
- `search_docs` over HTTP has not been tried with real data; its test checks only which tenant it is given.
- A second **real** tenant has not been tried; the separation is tested with made-up tenants.

## Quick check
- Where does the tenant come from in stdio and in HTTP?
- Why does `build_server` take a function?
- Why is my login token refused by the MCP server?
- What would be wrong with calling `get_context()` once at start?
