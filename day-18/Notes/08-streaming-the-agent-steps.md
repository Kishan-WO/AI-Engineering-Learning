# Streaming the agent's steps over SSE (task 6)

Built and tried on 10 Dec 2026. Files: `services/agent_stream.py`, and two new routes in `api/v1/agent.py`.

## What I asked
`POST /agent` says nothing until the whole run is over, which can take many seconds. How can the client see each step as it happens?

## 1. The routes
| Route | Does |
|---|---|
| `POST /api/v1/agent/stream` | starts a run and streams it |
| `POST /api/v1/agent/{run_id}/approve/stream` | sends the yes or no and streams the rest |

The old routes stay, and both kinds work on the same runs.

## 2. The events
| Event | Meaning |
|---|---|
| `start` | the run id |
| `model` | the model asked for tools: which, and with what arguments |
| `decision` | my yes or no |
| `tool_result` | a tool ran: did it work, how big was the result |
| `waiting_for_approval` | **end**: what will run if I say yes |
| `done` | **end**: the answer, why it stopped, steps, model calls, cost |
| `error` | **end**: a plain message; the real error goes to the log |

The **text** a tool returned is never sent, only its size. So the stream shows the path of the run, not what my documents say.

## 3. How it works
LangGraph can report what each node changed:
```python
async for update in APPROVAL_GRAPH.astream(..., stream_mode="updates"):
    for node, change in update.items():
        ...   # turn the change into an event
```
| Node that finished | Event |
|---|---|
| `model`, asking for tools | `model` |
| `approval`, with an answer | `decision` |
| `tools` | one `tool_result` per call |

After the loop the saved state says whether the run finished or is waiting.

On a resumed run, the list of actions already holds the old ones, so the code remembers how many were reported and sends only the new ones.

Node picture: `res.write("event: model\ndata: {...}\n\n")` after each step, with `Content-Type: text/event-stream`.

## 4. How a stream ends
| Why | What happens to the run |
|---|---|
| it finished, or it waits | saved **before** the last event is sent, so an immediate approval finds it |
| the client closed the connection | stopped and dropped: no more model calls |
| something broke | an `error` event, and the run is dropped |

## 5. Tested
- 11 tests for the events and 8 over HTTP. All 1388 tests of the project pass.
- I broke it 13 ways (old results repeated, tool text leaking into an event, the real error sent to the client, the run not saved, the client leaving ignored, the answer inverted, and others). Every break made a test fail.

### With the real model
I asked it to search my documents about CORS **and then** create a ticket.

| Run | What happened |
|---|---|
| 1 and 2 | it searched, answered, and **never asked for the ticket** |
| 3 | searched at 1.6 s, asked for `create_ticket` at 4.1 s, then **waited**. 0 tickets |
| yes | `decision`, `tool_result` at once, the answer after 4.7 s. **1 ticket** |
| a second yes | 409, still 1 ticket |

So the streaming and the approval work. The model skipping the second half of a two-part request, 2 times out of 3, is a weakness of the model and prompt, not of the stream. I did not change the prompt.

## 5a. The page in the frontend
An **Agent** page shows the stream: `frontend/src/pages/Agent.jsx`.

| File | Job |
|---|---|
| `pages/Agent.jsx` | the question, the run, and which part is shown |
| `components/agent/AgentSteps.jsx` | one line for each event |
| `components/agent/ApprovalCard.jsx` | what will be done, with Approve and Reject |
| `components/agent/tools.js` | readable names for the tools |
| `api/client.js` | `streamAgent` and `streamDecision` |

The browser's `EventSource` cannot send a POST body or an `Authorization` header, so the page reads the stream with `fetch` and splits it into events itself, as my Chat page already does.

I tried it in a browser with the real routes and a scripted test model: the steps appeared one by one, Approve created the ticket, Reject did not, and the console showed no errors.

## 6. Limits
- If the connection drops right after I approve, the run is dropped, and the API cannot tell me whether the action was done.
- The words of the answer are not streamed one by one: `done` brings the whole answer.
- Memory only, one process (the same as the approval, see note 05).

## Quick check
1. What does `stream_mode="updates"` give?
2. Why is the run saved before the last event is sent, not after?
3. Why does an event carry the size of a tool result and not its text?
4. What happens to the model calls when the client closes the page?
