# The tool loop of `/chat`

Goes with `learning/1.the-tool-calling-loop.md`.

## What I asked
"Explain me about the chat loop."

## The short answer
It is the code that lets the model **use tools before it answers**. It runs only when the request has `use_tools: true`.

```text
ask the model
   ├─ it answers in text      -> finished
   └─ it asks for tools       -> run them, add the results, ask again
```
The model only **asks**. My code **runs** the tools and decides when to stop.

## The code, simplified
```python
messages = list(request.messages)       # history + the question
rounds = 0

while True:
    may_call = rounds < max_rounds      # 1. are tools still allowed?

    response = await client.generate(...)        # 2. ask the model

    if not response.tool_calls or not may_call:  # 3. finished?
        return ToolLoopResult(text=response.text or NO_ANSWER, ...)

    rounds += 1
    messages.append(assistant message with the calls)       # 4. remember the request
    results = await asyncio.gather(*(run each call))        # 5. run them together
    for call, result in zip(calls, results):                # 6. add the results
        messages.append(tool message with call.id)
    # back to the top
```

## Example: "What time is it, and what is 1 USD in INR?"
| Turn | What the model gets | What it replies | My code |
|---|---|---|---|
| 1 | the question and the list of tools | "call `get_current_time` and `get_exchange_rate`" | runs both in parallel |
| 2 | the question, its request and both results | an answer in words | no tool calls, so it returns |

(An illustration, not a real run.)

## What stops it
| Limit | Value | What happens |
|---|---|---|
| rounds of tools | `CHAT_TOOL_MAX_ROUNDS`, 4 by default | after that tools are switched off (`tool_choice: "none"`) and it must answer |
| calls in one round | 5 (`MAX_CALLS_PER_ROUND`) | extra calls get an error result and are not run |
| each tool | its own timeout | an error result goes back to the model |

If the model still asks for tools after being told not to, the loop ignores that and returns its text, or "I could not finish this answer with the tools available." The stop reason is then `max_rounds`.

With the default there are at most **5 model calls**: 4 rounds with tools and one last answer.

## When something fails
| Failure | Result |
|---|---|
| a tool fails or times out | the model is told and can explain or try something else |
| unreadable arguments | the model is told "send one JSON object" |
| the **model** call fails | the request ends with a `502` |

## How `/chat` uses it
```text
use_tools false -> client.stream(...)    text arrives word by word
use_tools true  -> run_tool_loop(...)    runs completely first
                   replay(outcome)       sends the answer as ONE "token" event
                   done                  also lists tools and tool_rounds
```
`replay` makes the finished answer look like a stream, so the rest of the route stays the same.

## What it does not do yet
- No limit on the **total time or cost** of a run.
- No **loop detection**: the same call can repeat until the round limit.
- The steps are not streamed; the user waits.
- Every round resends the whole history, so cost grows each time.

The first two are what Day 18 asks me to add when I turn this into an agent.

Code: [loop.py, lines 52-110](../../../ai-service/src/ai_service/services/tools/loop.py#L52-L110) (the loop), [lines 207-214](../../../ai-service/src/ai_service/services/tools/loop.py#L207-L214) (`replay`), [chat.py, lines 112-144](../../../ai-service/src/ai_service/api/v1/chat.py#L112-L144) (the route).

## Quick check
- Who runs the tools, and who decides when the loop stops?
- What changes in the round after the maximum?
- Why does a tool failure not end the request, while a model failure does?
- Why does the user see the answer all at once with tools?
