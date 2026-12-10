# The streaming routes in `agent.py`, line by line

Written on 10 Dec 2026. File: `ai-service/src/ai_service/api/v1/agent.py` (the part added in task 6).

## What I asked
What does each line of the streaming code in `agent.py` do?

## 1. The picture
```text
browser                    agent.py                        agent_stream.py
   | POST /agent/stream       |                                  |
   |------------------------->| start_stream: checks, builds --->| stream_start (events)
   |                          |                                  |
   |<-- event: start ---------| agent_sse: takes one event,  <---| yield
   |<-- event: model ---------|            turns it to text  <---| yield
   |<-- event: waiting -------|            saves the run     <---| yield (last)
```
`agent_stream.py` makes the events. `agent.py` sends them to the browser.

## 2. The new imports
```python
import logging                                   # to write log lines
from collections.abc import AsyncGenerator, Callable   # types: an async generator, a function

from fastapi.responses import StreamingResponse  # a response sent piece by piece

# sse_event turns a name and data into SSE text; DisconnectCheck = "has an is_disconnected()"
from ai_service.api.v1.stream import DisconnectCheck, sse_event
# the event type, and the two functions that produce events
from ai_service.services.agent_stream import AgentEvent, stream_resume, stream_start

logger = logging.getLogger("ai_service.agent")   # this module's logger
```

`sse_event` is in `stream.py`:
```python
def sse_event(event: str, data: dict[str, object]) -> str:
    # the SSE format: an "event:" line, a "data:" line, and an EMPTY line that ends it
    return f"event: {event}\ndata: {json.dumps(data)}\n\n"
```

## 3. Two constants
```python
SSE_HEADERS = {
    "Cache-Control": "no-cache",      # never serve a stream from a cache
    "X-Accel-Buffering": "no",        # tell nginx: pass each piece on at once, do not collect
}
STREAM_FAILED: dict[str, object] = {  # what the client is told when something breaks
    "code": "INTERNAL_ERROR",
    "message": "The run could not be finished.",    # nothing about the real error
}
```

## 4. `agent_sse`: the sender
```python
async def agent_sse(
    request: DisconnectCheck,              # used to ask "is the browser still there?"
    events: AsyncGenerator[AgentEvent],    # the events of the run, one at a time
    run_id: uuid.UUID,                     # which run
    keep: Callable[[RunOutcome], None],    # a function that saves the run in the store
) -> AsyncGenerator[str]:                  # it gives back pieces of text
    kept = False                           # has the run been saved yet?
    try:
        async for event in events:         # wait for the next step of the agent
            if event.outcome is not None:  # only the LAST event has an outcome
                keep(event.outcome)        # save the run BEFORE telling the browser,
                kept = True                # so a quick "approve" finds it
            if await request.is_disconnected():     # did the browser close?
                logger.info("agent stream: the client left", extra={"run_id": str(run_id)})
                return                     # stop here; `finally` below still runs
            data = event.data
            if event.name == "waiting_for_approval":
                # {**data, ...} = a copy with one more key, like {...data, x} in JS
                data = {**data, "expires_in_seconds": agent_runs.WAITING_TTL_SECONDS}
            yield sse_event(event.name, data)       # SEND this one now
    except Exception:                      # something unexpected broke
        logger.exception("agent stream failed")     # full error, in our log only
        yield sse_event("error", STREAM_FAILED)     # a plain message to the browser
    finally:                               # runs in every case
        await events.aclose()              # stop the agent: no more model calls
        if not kept:                       # the run never reached its end
            RUNS.discard(run_id)           # so remove it and its saved state
```

`yield` is the key word: the function **sends one piece and pauses**, then continues when the next one is wanted. In Node it is `res.write(...)` inside a loop.

`try / except / finally` can end three ways:

| What happened | `except` runs | `kept` | Result |
|---|---|---|---|
| finished or waiting | no | true | the run stays in the store |
| the browser left | no | false (if before the end) | the run is dropped |
| an error | yes | false | `error` event, run dropped |

## 5. `start_stream`: start a run and watch it
```python
@router.post("/stream", response_class=StreamingResponse)   # POST /api/v1/agent/stream
async def start_stream(
    body: AgentRunRequest,            # the JSON body: {"question": "..."}
    request: Request,                 # the raw request
    user: CurrentUser,                # the logged-in user (401 if none)
    settings: AppSettings,            # configuration
    llm: Llm,                         # the model clients
    session_factory: SessionFactory,  # to open database sessions
    http_client: HttpClient,          # for calls to other services
    reranker: RerankerDep,            # for the document search
) -> StreamingResponse:
    RUNS.purge()                      # remove old, unanswered runs
    if RUNS.waiting_count(user.id) >= agent_runs.MAX_WAITING_PER_USER:
        raise TooManyAgentRunsError() # 429; raised BEFORE the stream, so it is a normal error

    run_id = uuid.uuid4()             # a new id
    tenant_id, user_id = user.tenant_id, user.id   # copy them now: used later, after the
                                                   # request's database session may be gone
    events = stream_start(            # NOTHING RUNS YET: this only prepares the generator
        str(run_id),
        llm.get("hosted"),            # the model
        body.question,
        AGENT_TOOLS,                  # the safe tools and create_ticket
        _tool_context(request, user, settings, session_factory, http_client, reranker),
        system=get_prompt("agent_system", "v1").render(),   # the instructions
        prices=settings.LLM_PRICES,   # for the cost limit
        limits=AgentLimits(),         # 6 steps, 60 s, 0.05 USD
        context=_call_context(request, user),               # who is asking, for logs
    )

    def keep(outcome: RunOutcome) -> None:
        RUNS.add(run_id, tenant_id, user_id, outcome)       # for a NEW run: add it

    return StreamingResponse(
        agent_sse(request, events, run_id, keep),   # FastAPI reads this and sends each piece
        media_type="text/event-stream",             # tells the browser it is SSE
        headers=SSE_HEADERS,
    )
```

## 6. `approve_stream`: answer, and watch the rest
```python
@router.post("/{run_id}/approve/stream", response_class=StreamingResponse)
async def approve_stream(
    run_id: uuid.UUID,                # from the URL; a bad id gives 422
    body: DecisionRequest,            # {"approve": true} or false
    ...                               # the same dependencies as above
) -> StreamingResponse:
    RUNS.purge()
    record = RUNS.claim(run_id, user.id)   # yours? still waiting? only once (404 / 409)
    events = stream_resume(                # continue the paused run
        str(run_id),
        body.approve,                      # your yes or no
        llm.get("hosted"),
        AGENT_TOOLS,
        _tool_context(request, user, settings, session_factory, http_client, reranker),
        prices=settings.LLM_PRICES,
        seconds_left=record.outcome.seconds_left,   # the time it had left
        limits=AgentLimits(),
        context=_call_context(request, user),
    )

    def keep(outcome: RunOutcome) -> None:
        RUNS.settle(record, outcome)       # for an OLD run: update it

    return StreamingResponse(
        agent_sse(request, events, run_id, keep),
        media_type="text/event-stream",
        headers=SSE_HEADERS,
    )
```

## 7. The two routes side by side
| | `start_stream` | `approve_stream` |
|---|---|---|
| first check | not too many waiting runs | the run is yours and waiting |
| events from | `stream_start` | `stream_resume` |
| `keep` does | `RUNS.add` (new) | `RUNS.settle` (update) |
| sending | `agent_sse` | `agent_sse` |

## Quick check
1. What does `yield` do in `agent_sse`?
2. Why is the run saved before the last event is sent?
3. Why are `tenant_id` and `user_id` copied into variables first?
4. Which part runs even when the browser closes the page?
