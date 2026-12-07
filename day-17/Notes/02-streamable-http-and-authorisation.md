# Streamable HTTP and authorisation

Goes with `learning/2.transports-auth-and-security.md`, sections 2 and 3.

From the official MCP specification `2026-07-28`, read on 7 Dec 2026. I have not run an MCP server yet, so the request below is an illustration.

## What I asked
"Explain this": one `/mcp` endpoint with POST, JSON or SSE answers, the required headers, no sessions, the `Origin` check, and authorisation with OAuth 2.1 compared with reusing my own JWT.

## 1. The idea
With stdio, the client starts the server on my own computer. With **Streamable HTTP**, the server runs somewhere and clients call it over HTTP, like my FastAPI app.

## 2. One endpoint, always POST
A REST API has many routes. MCP has **one**, usually `/mcp`, and the JSON body says what is wanted.

```text
POST /mcp
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: search_docs
Authorization: Bearer <token>
Accept: application/json, text/event-stream

{ "jsonrpc": "2.0", "id": 1, "method": "tools/call",
  "params": { "name": "search_docs", "arguments": { "query": "leave policy" } } }
```
(Shortened: the body also carries version details in `_meta`.)

| Header | Says | Needed on |
|---|---|---|
| `MCP-Protocol-Version` | which version of the rules | every request |
| `Mcp-Method` | what is wanted | every request |
| `Mcp-Name` | which tool, resource or prompt | `tools/call`, `resources/read`, `prompts/get` |

The headers repeat what is in the body, so a gateway or a log can route and count requests without reading the body.

## 3. Two kinds of answer
| Answer | When | Like |
|---|---|---|
| JSON | one result | a normal API response |
| SSE stream | messages on the way, then the result | my `/chat` token stream |

The client must handle both.

## 4. No sessions
Each request carries everything it needs. There is no `Mcp-Session-Id`, so any copy of the server can answer any request.

## 5. The `Origin` check
A web page open in my browser can send requests to `127.0.0.1`. A bad website could try to call my **local** MCP server.

```text
evil-site.com ──(my browser)──> http://127.0.0.1:8000/mcp
Origin: https://evil-site.com   -> the server must answer 403
```
The browser sets `Origin` itself and the page cannot change it. Listening on `127.0.0.1` only also keeps other computers out.

## 6. Authorisation
**Optional** in the protocol: a public server may have none. Mine returns private documents, so it must have it. It applies to HTTP; a stdio server takes credentials from the environment.

### OAuth 2.1 in plain words
| Part | Its job | Hotel version |
|---|---|---|
| Authorisation server | logs the person in, gives a token | reception |
| Client | the AI app that holds the token | the guest |
| MCP server (the resource) | checks the token, serves data | the room door |

| Term | Meaning |
|---|---|
| Protected Resource Metadata (RFC 9728) | the server publishes a small document: "get your token from here" |
| Resource-bound token (RFC 8707) | the token says which server it is for (the "audience") |

### Token rules
| Rule | Why |
|---|---|
| send it in `Authorization: Bearer ...` on every request | URLs end up in logs and history |
| accept only tokens made for this server | a token for another app must not open it |
| never pass the token on to another service | that service could use it as me |

## 7. Task 4: reusing my JWT
My login token holds `sub` (the user), `tenant_id`, `iat` and `exp`. It has **no audience** (`aud`) and no issuer (`iss`).
Code: [security.py](../../../ai-service/src/ai_service/core/security.py).

| | My JWT check | MCP's OAuth way |
|---|---|---|
| the token is genuine and not expired | yes | yes |
| gives the user and tenant | yes | yes |
| says "only for the MCP server" | **no** | yes |
| the client can discover where to log in | **no** | yes |

So the same token that opens my web app would open the MCP server, for as long as it is valid (24 hours by default). That is acceptable for learning on my PC, and I should say it openly.

**To get closer:** issue a separate, short-lived token with an audience for the MCP server, and check that audience there.

**Must be right in every version:**
```python
tenant_id = verified_token["tenant_id"]    # right
tenant_id = tool_arguments["tenant_id"]    # never
```
My API also checks that the user still exists and belongs to that tenant (`get_current_user` in `api/deps.py`). The MCP server should do the same.

## Interview answer
> "Streamable HTTP exposes one POST endpoint, replies with JSON or SSE, is stateless and must validate the Origin header. Authorisation is optional in the protocol and based on OAuth 2.1 with audience-bound tokens. My version reuses the app's JWT, which is a plain bearer check without an audience claim, and the tenant comes only from the verified token."

(Say the last sentence in the present tense only after task 4 is built.)

## Quick check
- Why is there only one endpoint, and what says what is wanted?
- Which attack does the `Origin` check stop?
- What does "audience" add to a token?
- What is missing from my JWT compared with the MCP way?
