# Revision, Day 3: the FastAPI base service

15 questions with answers: **7 technical** (T) and **8 decision-based** (D). Day 3 is where `ai-service` starts, so the code is in the **`ai-service`** repository.

## How I answer
| Kind | Shape of a good answer |
|---|---|
| **Technical** | 1. the direct answer in one sentence → 2. a tiny example → 3. the mistake it prevents |
| **Decision** | 1. what I chose → 2. why → 3. what it costs → 4. when I would choose differently |

**Looking up the code:** each question has a table of files and line numbers. Click a link, or open the file, press `Ctrl+G` and type the line number.
- The line numbers are for the **`main` branch as of 3 December 2026**. The files have grown since Day 3 (for example, the middleware now has tracing from Day 15). The branch `day-3` shows the code as it was then.
- Links into `ai-service` work on my PC, not on GitHub.

**For test practice:** read only the question, answer aloud in under a minute, then compare. Mark each one: ✅ knew it, 🟡 partly, ❌ no.

---

## Technical questions

### T1. How does dependency injection work in FastAPI?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [deps.py:27-28](../../ai-service/src/ai_service/api/deps.py#L27-L28) | `DbSession` and `AppSettings` as reusable types |
| [deps.py:36-61](../../ai-service/src/ai_service/api/deps.py#L36-L61) | `get_current_user` depends on the token and the session; `CurrentUser` |
| [documents.py:53-60](../../ai-service/src/ai_service/api/v1/documents.py#L53-L60) | a route just asks for what it needs |

**Answer:** A route declares what it needs as parameters, with `Depends(...)`. FastAPI calls those functions first, including their own dependencies, and passes the results in.
```python
CurrentUser = Annotated[User, Depends(get_current_user)]
async def me(user: CurrentUser, session: DbSession): ...
```
**Express comparison:** like middleware that puts `req.user`, but typed, and only for the routes that ask.
**Why it matters:** tests can replace any dependency (T7).

### T2. How do you manage database sessions with async SQLAlchemy? Why `expire_on_commit=False`?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [session.py:18-25](../../ai-service/src/ai_service/db/session.py#L18-L25) | one engine; `hide_parameters`, `pool_pre_ping` |
| [session.py:28-33](../../ai-service/src/ai_service/db/session.py#L28-L33) | the session factory |
| [session.py:36-44](../../ai-service/src/ai_service/db/session.py#L36-L44) | one session per request, as a `yield` dependency |

**Answer:** One **engine** (with the connection pool) for the process, and one **session** per request. With `expire_on_commit=False`, objects keep their values after a commit. Otherwise reading `user.id` would need a new query, which in async code fails outside an `await`.
**Details:** `pool_pre_ping` checks a connection before using it; `hide_parameters` keeps document texts and password hashes out of logs.

### T3. How does login with JWT work in your service?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [security.py:25-48](../../ai-service/src/ai_service/core/security.py#L25-L48) | creating the token with `exp` and `iat` |
| [security.py:51-61](../../ai-service/src/ai_service/core/security.py#L51-L61) | decoding, with the algorithm list and required claims |
| [auth_service.py:52-56](../../ai-service/src/ai_service/services/auth_service.py#L52-L56) | `sub` = user id, `tenant_id` |
| [deps.py:41-58](../../ai-service/src/ai_service/api/deps.py#L41-L58) | checking the token on each request |

**Answer:** After the password check the server **signs** a token holding the user id and the tenant id. The client sends it as `Authorization: Bearer ...`. The server verifies the signature and expiry on every request; it stores no session.
**Important:** a JWT is signed, **not encrypted**: anyone can read it, so no secrets go inside.
**Follow-up:** *Why give `algorithms=[...]` when decoding?* So the token cannot choose how it is verified.

### T4. How are passwords stored?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [security.py:12-22](../../ai-service/src/ai_service/core/security.py#L12-L22) | `pwdlib` with the recommended hasher (Argon2) |
| [auth_service.py:42-49](../../ai-service/src/ai_service/services/auth_service.py#L42-L49) | verifying at login |

**Answer:** Never as plain text and never with reversible encryption: as an **Argon2 hash**, which is deliberately slow and salted. At login the given password is verified against the hash.
**Why not `passlib`:** it is unmaintained and needs the `crypt` module, which Python 3.13+ removed.

### T5. How is every error returned in the same shape?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [exceptions.py:6-23](../../ai-service/src/ai_service/core/exceptions.py#L6-L23) | `AppError`: status, code, message |
| [exceptions.py:51-67](../../ai-service/src/ai_service/core/exceptions.py#L51-L67) | two subclasses |
| [middlewares.py:119-139](../../ai-service/src/ai_service/core/middlewares.py#L119-L139) | building the envelope |
| [middlewares.py:171-183](../../ai-service/src/ai_service/core/middlewares.py#L171-L183) | unexpected errors, and the registration of the handlers |

**Answer:** Services raise my own exceptions; handlers turn them, and also validation, HTTP and unexpected errors, into `{"error": {"code", "message", "request_id", "details"}}`. An unexpected error is logged with its traceback, but the client only gets "Internal server error".
**Why a `code`:** a frontend can react to `DUPLICATE_DOCUMENT` without reading the message text.

### T6. What does your middleware do, and why is it plain ASGI?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [middlewares.py:46-75](../../ai-service/src/ai_service/core/middlewares.py#L46-L75) | request id, timing, headers |
| [middlewares.py:86-106](../../ai-service/src/ai_service/core/middlewares.py#L86-L106) | one JSON log line, also when it fails |
| [test_middleware.py:28](../../ai-service/tests/test_middleware.py#L28) | an unsafe client id is replaced |

**Answer:** It gives each request an id, adds `X-Request-ID` and `X-Process-Time`, and logs one line. It is a plain ASGI class because `BaseHTTPMiddleware` wraps the response, which makes streaming and detecting a disconnect harder.
**Security detail:** a client's own request id is accepted only if it is 1 to 64 safe characters, because it goes into logs and headers.

### T7. How do you test the app without a real database?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [conftest.py:55-63](../../ai-service/tests/conftest.py#L55-L63) | SQLite in memory with `StaticPool` |
| [conftest.py:77-89](../../ai-service/tests/conftest.py#L77-L89) | `dependency_overrides` |
| [conftest.py:92-96](../../ai-service/tests/conftest.py#L92-L96) | calling the app without a server |

**Answer:** I replace dependencies: the database session becomes SQLite in memory, and `httpx.ASGITransport` calls the app directly.
**Two traps:** without `StaticPool` each new connection sees an empty database; SQLite needs `PRAGMA foreign_keys=ON`.
**Honest limit:** SQLite is not PostgreSQL. Things like `JSONB`, full-text search and vectors need a real PostgreSQL check.

---

## Decision-based questions

### D1. How did you design multi-tenancy, and where is it enforced?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [document.py:26-30](../../ai-service/src/ai_service/db/models/document.py#L26-L30) | `tenant_id` column, indexed |
| [documents.py:42-44](../../ai-service/src/ai_service/api/v1/documents.py#L42-L44) | the tenant comes from the signed-in user |
| [document_service.py:122-147](../../ai-service/src/ai_service/services/document_service.py#L122-L147) | every query filters by tenant |
| [test_isolation.py:23-47](../../ai-service/tests/test_isolation.py#L23-L47) | the test of the core rule |

- **Choice:** one database and one schema, with a `tenant_id` on the rows; the id comes **only** from the authenticated user.
- **Why:** simple to run and cheap at this size. Taking `tenant_id` from the request would let anyone read another tenant.
- **Cost:** one forgotten `where` leaks data. That is why there are isolation tests.
- **When differently:** strict legal separation or very large customers: a schema or database per tenant, or PostgreSQL row-level security as a second guard.

### D2. Why do you return 404 and not 403 for another tenant's document?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [document_service.py:138-147](../../ai-service/src/ai_service/services/document_service.py#L138-L147) | the query includes the tenant, so "foreign" equals "missing" |
| [exceptions.py:51-56](../../ai-service/src/ai_service/core/exceptions.py#L51-L56) | the comment in the error |
| [test_isolation.py:50-60](../../ai-service/tests/test_isolation.py#L50-L60) | same status and body |

- **Choice:** "not found", exactly like an id that does not exist.
- **Why:** 403 would confirm that the id exists, so someone could probe for ids.
- **Cost:** a real user with a wrong link gets a less helpful message.

### D3. How do you stop attackers from finding out which emails are registered?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [auth_service.py:20-22](../../ai-service/src/ai_service/services/auth_service.py#L20-L22) | a dummy hash |
| [auth_service.py:42-49](../../ai-service/src/ai_service/services/auth_service.py#L42-L49) | always verify, one error |
| [test_auth.py:69](../../ai-service/tests/test_auth.py#L69) | the failures look the same |

- **Choice:** the same message for unknown email and wrong password, and a password hash is verified even when the user does not exist.
- **Why:** otherwise the answer, or its **speed**, would show which emails exist.
- **Honest limit:** registration still says "an account with this email already exists", so emails can be probed there. Fixing it needs email confirmation; rate limiting would also help.

### D4. Why do the services call `commit()`, and not the session dependency after `yield`?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [auth_service.py:33-39](../../ai-service/src/ai_service/services/auth_service.py#L33-L39) | commit and handle the race |
| [session.py:38-44](../../ai-service/src/ai_service/db/session.py#L38-L44) | the dependency's commit is only a safety net |

- **Choice:** services commit.
- **Why:** I **measured** that with FastAPI 0.162 the code after `yield` runs **after the response is sent**. A commit there means the client can get "201 Created" before the data is saved, and a failed commit is invisible to it.
- **Cost:** every write function must remember to commit.

### D5. How do you handle two requests that upload the same file at the same time?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [document_service.py:81-84](../../ai-service/src/ai_service/services/document_service.py#L81-L84) | the hash and the early check |
| [document_service.py:102-109](../../ai-service/src/ai_service/services/document_service.py#L102-L109) | `IntegrityError` handled |
| [document.py:61-67](../../ai-service/src/ai_service/db/models/document.py#L61-L67) | unique `(tenant_id, content_hash)` |
| [test_documents.py:106](../../ai-service/tests/test_documents.py#L106) | same content under a new name is refused |

- **Choice:** a SHA-256 of the **raw bytes**, with a unique constraint per tenant.
- **Why:** "check, then insert" is not enough: both requests can pass the check. The **database constraint** is the real guard, and I turn its error into a 409.
- **Why bytes, not file name:** the same file with a new name is detected; a changed PDF is a new document.
- **Cost:** a one-character change makes a new document.

### D6. How do you protect the upload endpoint?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [document_service.py:29-40](../../ai-service/src/ai_service/services/document_service.py#L29-L40) | read in 1 MB chunks, stop at the limit |
| [document_service.py:71-79](../../ai-service/src/ai_service/services/document_service.py#L71-L79) | safe file name, allowed types, parsing in a thread, NUL removed |
| [document_service.py:43-59](../../ai-service/src/ai_service/services/document_service.py#L43-L59) | broken or encrypted PDFs, non UTF-8 text |
| [test_documents.py:73](../../ai-service/tests/test_documents.py#L73) | over 20 MB gives 413 |

- **Choices:** a size limit enforced **while reading**; only `.txt`, `.md`, `.pdf`; `Path(...).name` so a name cannot contain folders; PDF parsing in `asyncio.to_thread`; NUL characters removed because PostgreSQL text cannot hold them.
- **Why the thread:** `pypdf` is blocking, and would freeze the event loop (Day 2).
- **Limits:** the type is judged by the **file extension**; a thread does not make parsing cheaper, so very heavy files should move to a background worker (Day 12 adds one).

### D7. Why are configuration and secrets validated at startup?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [config.py:23-39](../../ai-service/src/ai_service/core/config.py#L23-L39) | `SECRET_KEY` and `DATABASE_URL` required, no default |
| [config.py:213-219](../../ai-service/src/ai_service/core/config.py#L213-L219) | the database URL must use an async driver |
| [config.py:228-231](../../ai-service/src/ai_service/core/config.py#L228-L231) | the cached `get_settings` |

- **Choice:** no default for the secret (at least 32 characters) and the database URL.
- **Why:** the app **fails at start** with a clear message, not later in a user's request. A default secret would end up in production.
- **Cost:** a little more setup for a new developer; `.env.example` helps.

### D8. In the streaming demo, how do you handle a client that disconnects?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [stream.py:29-31](../../ai-service/src/ai_service/api/v1/stream.py#L29-L31) | the format of one Server-Sent Event |
| [stream.py:44-58](../../ai-service/src/ai_service/api/v1/stream.py#L44-L58) | two ways to notice a disconnect |
| [stream.py:73-77](../../ai-service/src/ai_service/api/v1/stream.py#L73-L77) | the response and its headers |

- **Choice:** check `request.is_disconnected()` between words **and** catch `CancelledError`, then re-raise it.
- **Why both:** the check only works while my code is running; if the client leaves while I am waiting, the server **cancels** the task. I saw this on the real server.
- **Why re-raise:** swallowing a cancellation breaks how asyncio stops tasks.
- **Why SSE, not WebSocket:** the data flows one way, over ordinary HTTP. A WebSocket fits two-way chat.

---

## Quick revision card
| Topic | One line to remember |
|---|---|
| Dependencies | ask for what you need; tests replace them |
| Session | one engine per process, one session per request |
| JWT | signed, not encrypted |
| Passwords | Argon2 hash, never plain |
| Tenant | from the token, never from the request |
| Foreign resource | 404, not 403 |
| Commit | in the service, before the response |
| Duplicates | the database constraint is the real guard |
| Errors | one envelope with a stable code |
| Disconnect | check **and** catch cancellation |
