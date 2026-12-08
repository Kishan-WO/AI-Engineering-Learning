# Connecting `/chat` to my MCP server, step by step (task 6)

Written on 8 Dec 2026.

## What I asked
Explain each step of the integration.

## 1. The goal
```text
before:  /chat -> tool loop -> ToolRegistry -> search runs inside the API
after:   /chat -> tool loop -> McpTools ----> MCP server -> search runs inside the server
                                  |
                                  +---------> ToolRegistry -> time, exchange rate
```
`/chat` becomes an **MCP client**, the same role as the Inspector or Claude Code had before.

| Step | Question it answers | Files |
|---|---|---|
| 1 | How does my app talk to the server? | `mcp_tools.py` (new), `exceptions.py` |
| 2 | How can the loop use it? | `registry.py`, `loop.py` |
| 3 | When is it used, and for which user? | `config.py`, `deps.py`, `chat.py`, `test_chat.py` |

## 2. Step 1: the adapter and its error

### `mcp_tools.py`
An **adapter**: it makes the MCP server look like my registry.

| Part | Job |
|---|---|
| `McpConnection` | the server address and this user's token; opens a client |
| `McpTools.connect()` | asks the server for its tools (`tools/list`) |
| `McpTools.execute()` | sends a document tool to the server (`tools/call`), runs the others locally |

Every line is explained in note 12.

### `ToolServerUnavailableError`
```python
class ToolServerUnavailableError(AppError):
    status_code = 503
    code = "TOOL_SERVER_UNAVAILABLE"
    message = "The tool server could not be reached. Please try again."
```
`AppError` is turned into a JSON answer by my error handler. 503 means "something I depend on is not available". The user sees a fixed message, and the cause goes only to the log.

## 3. Step 2: an interface for the loop

The loop was typed `registry: ToolRegistry`, so the type checker would refuse `McpTools`.

```python
class ToolSet(Protocol):
    def names(self) -> list[str]: ...
    def schemas(self) -> list[dict[str, Any]]: ...
    def describe_arguments(self, name, raw_args) -> dict[str, Any]: ...
    async def execute(self, name, raw_args, ctx=None) -> ToolResult: ...
```
(Shortened: the real file has all the types.)

| Point | Meaning |
|---|---|
| `Protocol` | like a TypeScript `interface` |
| no `extends` | a class fits if it **has** these methods. This is called structural typing, and TypeScript does the same |
| `...` | no body, only the shape |

In `loop.py` only the type changed, in four places. The logic of the loop did not change at all.

## 4. Step 3: the switch and the wiring

### 3a. `config.py`: the switch
```python
CHAT_TOOLS_SOURCE: Literal["local", "mcp"] = "local"
```
Like `process.env.CHAT_TOOLS_SOURCE || "local"`, with a check: any other value stops the app at start. The default keeps the old behaviour, and I can go back without changing code.

### 3b. `deps.py`: a place for the test to plug in
```python
def get_mcp_transport() -> httpx2.AsyncBaseTransport | None:
    return None


McpTransport = Annotated[httpx2.AsyncBaseTransport | None, Depends(get_mcp_transport)]
```
`None` means a real network call. A test **overrides** this dependency with a transport that talks to the server in memory, so no port is opened. In Node words: injecting a mock HTTP client.

### 3c. `chat.py`: using it
```python
MCP_CHAT_TOKEN_LIFETIME = timedelta(minutes=5)
...
tools: ToolSet = tool_registry
if settings.CHAT_TOOLS_SOURCE == "mcp":
    token = create_mcp_token(user.id, user.tenant_id, MCP_CHAT_TOKEN_LIFETIME)
    connection = McpConnection(MCP_URL, token, mcp_transport)
    tools = await McpTools.connect(connection, local=tool_registry)
```

| Line | Meaning |
|---|---|
| `tools: ToolSet = tool_registry` | start with the local tools |
| `if ... == "mcp"` | change only when the switch says so |
| `create_mcp_token(...)` | a token for **this** logged-in user, made by the API itself |
| 5 minutes | one answer needs seconds. A leaked token is useless soon |
| `McpConnection(...)` | address, token, transport |
| `McpTools.connect(...)` | ask the server for its tools. A failure gives 503 |

Then `run_tool_loop` receives `tools` instead of `tool_registry`.

**Why not pass the user's login token to the server?** My MCP server accepts only tokens made for it (the `aud` claim). The login token is for the API, so the server answers 401.

### 3d. `test_chat.py`: one line
One test calls the `chat()` function directly, without FastAPI. Nothing fills the dependencies for it, so it passes `mcp_transport=None` itself.

## 5. One request from start to end (`mcp` mode)
```text
1. POST /chat  {use_tools: true}  + login token
2. the API finds the user and the tenant
3. the API makes a 5-minute MCP token for that user
4. McpTools.connect  ->  MCP server: tools/list
5. the model gets the question and the tool descriptions
6. the model asks for search_docs
7. McpTools.execute  ->  MCP server: tools/call
8. the server checks the token, takes the tenant from it, searches
9. the result goes back to the model
10. the model writes the answer, and /chat streams it
```
If step 4 fails, the request ends with 503 **before** anything is stored, because the conversation is saved later in `chat()`.

## 6. What changes when the server does the search
| | `local` | `mcp` |
|---|---|---|
| Where the search runs | inside the API process | inside the MCP server process |
| Which settings it uses | the API's | the **server's** (vector store, re-ranker) |
| Processes to run | 1 | 2 |
| Tenant comes from | the login | the MCP token |
| Cost per tool call | a function call | an HTTP connection |

## 7. State on 8 Dec 2026
- Steps 1 to 3 are in my code (commit `65d7b80` on `day-17`).
- 1303 tests pass and the type check passes.
- 5 extra tests of the `mcp` mode passed when run for a moment; they are not added to my tests yet.
- Tried with real data and the hosted model (`gemini-3.1-flash-lite`), two questions:

| Question | Tools through the MCP server | Time for the whole answer | Tokens in / out |
|---|---|---|---|
| how to let another origin call my FastAPI app | `search_docs` (5480 ms, first call) | 12.2 s | 2468 / 247 |
| read the whole CORS page and list the arguments | `search_docs` (611 ms), `get_document` (46 ms) | 7.3 s | 5383 / 411 |

- Connecting and listing the tools took 175 ms the first time and 21 ms the second.
- **Found:** with `DEBUG` on, the `mcp` library writes the tool arguments, including the search query, into my API log. My own tool logs only count the characters. I decided to leave it as it is. It appears only with `DEBUG` on, so `DEBUG` should stay off where real users ask questions.
- Later the same day: the 5 tests were added as `tests/test_mcp_tools.py` (1308 tests pass in all), and the comparison is in note 14.

## Quick check
1. Why did step 2 change types only?
2. Why does `/chat` make a new token instead of forwarding the login token?
3. The MCP server is not running. What does the user get, and is the question saved?
4. In `mcp` mode, I change the re-ranker setting only for the API. Does the document search change?
