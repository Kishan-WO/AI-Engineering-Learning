# `mcp_tools.py` line by line (task 6)

Written on 8 Dec 2026, for `ai-service/src/ai_service/services/tools/mcp_tools.py`.

## What I asked
What does every line of `mcp_tools.py` do?

## 1. The picture first
```text
before:  /chat -> tool loop -> ToolRegistry -> the tool
after:   /chat -> tool loop -> McpTools ----> MCP server -> search / read a document
                                  |
                                  +---------> ToolRegistry -> time, exchange rate
```
The loop only needs four methods: `names()`, `schemas()`, `describe_arguments()` and `execute()`. `McpTools` has the same four, so the loop cannot tell the difference. In Node words: two objects with the same interface, and the caller does not care which one it got.

The file has two classes:

| Class | Job | Node picture |
|---|---|---|
| `McpConnection` | how to reach the server as this user | an `axios.create({ baseURL, headers })` instance |
| `McpTools` | the tool list, and running a call | a service class that sits in front of two backends |

## 2. The top of the file
```python
"""/chat as an MCP client (Day 17, task 6).
...
"""
```
The module docstring. It says why the file exists. Here `/chat` is the **client** and my MCP server is the **server**.

### Imports
```python
import asyncio
import logging
from collections.abc import AsyncGenerator
from contextlib import asynccontextmanager
from dataclasses import dataclass, field
from typing import Any

import httpx2
from mcp import Client
from mcp.client.streamable_http import streamable_http_client

from ai_service.core.exceptions import ToolServerUnavailableError
from ai_service.services.tools.registry import ToolRegistry, ToolResult
```

| Import | Used for |
|---|---|
| `asyncio` | `asyncio.timeout`, a time limit |
| `logging` | writing warnings |
| `AsyncGenerator` | the return type of `client()` |
| `asynccontextmanager` | turns a function with `yield` into something usable with `async with` |
| `dataclass`, `field` | a small class without writing `__init__` |
| `Any` | "any type", like `any` in TypeScript |
| `httpx2` | the HTTP library the `mcp` package works with. It is installed because `mcp` depends on it |
| `Client` | the MCP client of the SDK |
| `streamable_http_client` | the HTTP transport: how the `Client` sends its messages |
| `ToolServerUnavailableError` | my new error, which becomes a 503 |
| `ToolRegistry`, `ToolResult` | the Day 16 registry, and the answer shape the loop expects |

The three groups are the standard library, installed packages, then my own code.

### Logger and constants
```python
logger = logging.getLogger("ai_service.tools")

REMOTE_TOOLS = ("search_docs", "get_document")
CALL_TIMEOUT_SECONDS = 30
MAX_ERROR_CHARACTERS = 300
```

| Line | Meaning |
|---|---|
| `logger` | the same logger name as the registry, so all tool logs sit together |
| `REMOTE_TOOLS` | an allow-list. Only these two are taken from the server. A tuple, so it cannot be changed by mistake |
| `CALL_TIMEOUT_SECONDS` | `/chat` never waits more than 30 seconds for one exchange with the server |
| `MAX_ERROR_CHARACTERS` | a long error text from the server is cut at 300 characters, so it does not fill the model's input |

## 3. `McpConnection`
```python
@dataclass(frozen=True)
class McpConnection:
    """Where the server is, and the token of the user who is asking."""

    url: str
    token: str = field(repr=False)  # never printed with the object
    transport: httpx2.AsyncBaseTransport | None = None  # for tests
```

| Line | Meaning |
|---|---|
| `@dataclass(frozen=True)` | Python writes `__init__` for me. `frozen` means the values cannot be changed after creation |
| `url: str` | the server address, `http://127.0.0.1:8765/mcp` |
| `token: str = field(repr=False)` | the user's MCP token. `repr=False` leaves it out when the object is printed or logged |
| `transport: ... = None` | `None` means a real network call. A test passes a fake one, so no server has to run |

`field(repr=False)` gives no default value, so `token` is still required.

### `client()`
```python
    @asynccontextmanager
    async def client(self) -> AsyncGenerator[Client]:
        async with httpx2.AsyncClient(
            headers={"Authorization": f"Bearer {self.token}"},
            timeout=CALL_TIMEOUT_SECONDS,
            transport=self.transport,
            trust_env=False,  # the token must not go through a proxy of the environment
        ) as http:
            async with Client(streamable_http_client(self.url, http_client=http)) as client:
                yield client
```

| Line | Meaning |
|---|---|
| `@asynccontextmanager` | lets me write `async with connection.client() as client:` |
| `async def client(self) -> AsyncGenerator[Client]` | it has a `yield`, so it is a generator that hands out one `Client` |
| `httpx2.AsyncClient(` | opens the HTTP client |
| `headers=...Bearer...` | every request carries the token. The server reads the tenant from it |
| `timeout=` | the limit for each HTTP request |
| `transport=self.transport` | the real network, or the test's fake |
| `trust_env=False` | ignore `HTTP_PROXY` and similar variables, so the token is not sent to a proxy |
| `Client(streamable_http_client(...))` | the MCP client on top of that HTTP client |
| `yield client` | the caller's block runs here. When it ends, both are closed, even after an error |

Node picture: a helper that opens a connection, runs my callback, and closes it in `finally`.

## 4. `McpTools`: creating it
```python
class McpTools:
    """One per chat request: it holds that user's token."""

    def __init__(
        self,
        connection: McpConnection,
        remote_schemas: list[dict[str, Any]],
        local: ToolRegistry,
    ) -> None:
        self._connection = connection
        self._remote = {schema["name"]: schema for schema in remote_schemas}
        self._local = local
```

| Line | Meaning |
|---|---|
| docstring | a new object for every chat request. Sharing one would mix up users' tokens |
| `connection` | how to reach the server |
| `remote_schemas` | the descriptions of the server's tools |
| `local` | the Day 16 registry |
| `self._remote = {...}` | the list turned into a lookup by name, like `Object.fromEntries` |
| `_` in front | "private, for this class only", by convention |

### `connect()`
```python
    @classmethod
    async def connect(cls, connection: McpConnection, local: ToolRegistry) -> McpTools:
        try:
            async with asyncio.timeout(CALL_TIMEOUT_SECONDS):
                async with connection.client() as client:
                    listed = await client.list_tools()
        except Exception as exc:
            logger.warning("mcp server unavailable: %s", type(exc).__name__)
            raise ToolServerUnavailableError() from exc
```

| Line | Meaning |
|---|---|
| `@classmethod`, `cls` | called on the class: `await McpTools.connect(...)`. Like a `static async create()` in JS |
| why not `__init__` | `__init__` cannot `await` |
| `asyncio.timeout(...)` | one limit for the whole block: open, ask, close |
| `client.list_tools()` | the `tools/list` message |
| `except Exception` | server down, wrong token, timeout: all handled the same way |
| `type(exc).__name__` | only the error's class name is logged, so no token or text leaks into the log |
| `raise ... from exc` | answer 503, and keep the real cause attached for debugging |

```python
        schemas = [
            {
                "name": tool.name,
                "description": tool.description or "",
                "parameters": tool.input_schema,
            }
            for tool in listed.tools
            if tool.name in REMOTE_TOOLS
        ]
        return cls(connection, schemas, local)
```

| Line | Meaning |
|---|---|
| `[ ... for tool in listed.tools ]` | a list comprehension, like `.filter().map()` |
| the three keys | the same shape as `Tool.schema()` in my registry. MCP calls it `input_schema`, my loop calls it `parameters` |
| `or ""` | a tool without a description gives an empty string, not `None` |
| `if tool.name in REMOTE_TOOLS` | the allow-list |
| `return cls(...)` | now build the object |

## 5. The four methods the loop uses

### `names()` and `schemas()`
```python
    def names(self) -> list[str]:
        return [schema["name"] for schema in self.schemas()]

    def schemas(self) -> list[dict[str, Any]]:
        mine = [s for s in self._local.schemas() if s["name"] not in REMOTE_TOOLS]
        return [*self._remote.values(), *mine]
```

| Line | Meaning |
|---|---|
| `names()` | built from `schemas()`, so the two always agree |
| `mine = [...]` | the local tools except the two document ones. The local `search_docs` is hidden |
| `[*a, *b]` | join two lists, like `[...a, ...b]` |

If the server stops offering `search_docs`, the local one does **not** take its place.

### `describe_arguments()`
```python
    def describe_arguments(self, name: str, raw_args: dict[str, Any] | None) -> dict[str, Any]:
        return self._local.describe_arguments(name, raw_args)
```
It decides what may be written to the log, and passes the job to the registry. `search_docs` is also registered locally, so its `max_results` is shown and its `query` only as a length. `get_document` exists only on the server, so the log shows only a count, `{"undeclared": 1}`.

### `execute()`: choosing where to run
```python
    async def execute(
        self, name: str, raw_args: dict[str, Any], ctx: object | None = None
    ) -> ToolResult:
        if name not in self.names():
            return ToolResult(
                ok=False, error=f"unknown tool: {name}", hint=f"use one of {self.names()}"
            )
        if name not in self._remote:
            return await self._local.execute(name, raw_args, ctx)
```

| Line | Meaning |
|---|---|
| the signature | the same as `ToolRegistry.execute`, so the loop needs no change in logic |
| `name not in self.names()` | the model invented a name: tell it which names exist |
| `name not in self._remote` | a local tool: run it here, with `ctx` |

### `execute()`: calling the server
```python
        try:
            # `ctx` is not sent: the server learns the tenant from the token
            async with asyncio.timeout(CALL_TIMEOUT_SECONDS):
                async with self._connection.client() as client:
                    result = await client.call_tool(name, raw_args)
        except Exception as exc:
            logger.warning("mcp tool %s failed: %s", name, type(exc).__name__)
            return ToolResult(
                ok=False, error="document server unavailable", hint="answer without it"
            )
```

| Line | Meaning |
|---|---|
| `ctx` not sent | the arguments come from the model, so a tenant must never travel in them |
| a new `client()` | one connection per call. My server is stateless, so there is nothing to keep open. The cost is a little time on every call |
| `call_tool(name, raw_args)` | the `tools/call` message. The **server** checks the arguments |
| `except` | a failure does not break the chat: the model is told, and it can still answer |

Compare with `connect()`: there a failure **raises**, here it **returns** an error. At the start nothing has been answered yet, so failing loudly is honest. During the loop the model can carry on.

### `execute()`: reading the answer
```python
        if result.is_error:
            said = " ".join(getattr(part, "text", "") for part in result.content)
            # a fixed `error` for our log; the server's own words go to the model only
            return ToolResult(
                ok=False,
                error="the document server refused the call",
                hint=said[:MAX_ERROR_CHARACTERS],
            )
        return ToolResult(ok=True, result=result.structured_content)
```

| Line | Meaning |
|---|---|
| `result.is_error` | the call arrived, but the tool refused it, for example a bad argument |
| `result.content` | a list of parts. `getattr(part, "text", "")` takes the text, or `""` if a part has none |
| `" ".join(...)` | the parts become one string |
| `error=` fixed text | this field goes into my log, so it must not carry the server's words |
| `hint=said[:300]` | the model gets the reason, cut to 300 characters, and can correct its call |
| `result.structured_content` | the answer as data (a dict), the same kind of thing a local tool returns |

## 6. Limits
- A new connection for every tool call.
- `get_current_time` and `get_exchange_rate` do not go through MCP.
- The address is `127.0.0.1`, so an API inside Docker cannot reach a server on my PC this way.
- The log for `get_document` shows less than for a local tool.

## 7. What was checked
A draft of this code, tried outside my project folder: all 1308 tests passed, and against my real HTTP server it listed the tools (217 ms) and read the CORS document (281 ms). No model was called, so I do not know yet whether the hosted model accepts the server's tool descriptions.

## Quick check
1. Why does `McpTools` have exactly these four methods?
2. The tool loop passes `ctx` to `execute`. Why is it not sent to the server?
3. The server is down. What happens in `connect()`, and what happens if it goes down during a later call?
4. What would go wrong if one `McpTools` object were shared by all users?
