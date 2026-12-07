# The four translation functions of the OpenAI-style adapter: which runs when

Goes with `learning/1.the-tool-calling-loop.md`, sections 4 to 6.

## What I asked
"Explain me which function you are using when?" for `_message`, `_sent_call`, `_tool_args` and `_received_call` in `services/llm_openai.py`.

## The idea
My app has its own message format. Gemini (through its OpenAI-compatible endpoint) has another. These functions translate between the two.

| Function | Direction | Called by | When |
|---|---|---|---|
| `_message` | mine → OpenAI | `_params` | before every request, once per message in the history |
| `_sent_call` | mine → OpenAI | `_message` | only for a message that has tool calls |
| `_tool_args` | mine → OpenAI | `generate` | to attach the tool list |
| `_received_call` | OpenAI → mine | `_to_response` | after the reply, once per tool the model asked for |

`_params` is used by `generate`, `generate_structured` and `stream`. `_tool_args` is used **only** by `generate`, so a stream never offers tools.

## One question through two rounds
User asks: **"What time is it?"** (the values below are illustrations)

### Round 1: ask the model
```text
generate()
 ├─ _params -> _message(user)   -> {"role": "user", "content": "What time is it?"}
 ├─ _tool_args(request)         -> {"tools": [...], "tool_choice": "auto"}
 │      ── send ──>
 │      <── "call get_current_time" ──
 └─ _to_response
      └─ _received_call(raw)    -> ToolCall(id="call_1", name="get_current_time", arguments={})
```
`_sent_call` is not used yet: nothing in the history has a tool call.

### In between: my loop runs the tool
None of the four run here. `tools/loop.py` runs `get_current_time` and adds two messages: the assistant's request for `call_1`, and a `tool` message with its result.

### Round 2: send the result back
```text
generate()
 ├─ _message(user)              -> plain message
 ├─ _message(assistant)         -> it has tool_calls
 │      └─ _sent_call(call)     -> {"id": "call_1", "type": "function", "function": {...}}
 ├─ _message(tool result)       -> {"role": "tool", "tool_call_id": "call_1", "content": "..."}
 ├─ _tool_args(request)         -> the tool list again
 │      ── send ──>
 │      <── "It is 3:10 pm" ──
 └─ _to_response                -> no tool calls, so _received_call does not run
```

## What each one does

### `_message`: three cases
| Message | Output |
|---|---|
| a tool result | `role: tool` with `tool_call_id` and the content |
| an assistant asking for tools | adds `tool_calls`; empty content becomes `None` |
| anything else | only `role` and `content` |

### `_sent_call`
Builds `{"id", "type": "function", "function": {"name", "arguments"}}`. The arguments are turned back into a **JSON string** (`json.dumps`). If there is `extra` (Gemini's thought signature), it is returned unchanged as `extra_content`.

### `_tool_args`
| Situation | Returns |
|---|---|
| no tools | `{}`, so the call looks exactly as before |
| rounds left | the tools and `"tool_choice": "auto"` |
| rounds used up | the tools and `"tool_choice": "none"` |

`**_tool_args(request)` spreads the dictionary into the call, like `...obj` in JavaScript.

### `_received_call`: it does not trust what arrives
| Problem | What happens |
|---|---|
| the arguments are not valid JSON | `arguments=None` |
| valid JSON but not an object | `arguments=None` |
| no id | one is made with `uuid4` |

With `arguments=None`, my loop answers the model "send one JSON object" instead of running the tool.

## Memory trick
```text
_message        = any message going OUT
_sent_call      = a tool call going OUT   (dict -> JSON string)
_tool_args      = the menu of tools going OUT
_received_call  = a tool call coming IN   (JSON string -> dict)
```

Code: [llm_openai.py, lines 103-150](../../../ai-service/src/ai_service/services/llm_openai.py#L103-L150) (the functions) and [lines 183-232](../../../ai-service/src/ai_service/services/llm_openai.py#L183-L232) (where they are used).

## Quick check
- Which of the four is not used in the first round, and why?
- Why does `_tool_args` return an empty dictionary sometimes?
- What happens when the model sends broken JSON as arguments?
- Where is a tool call a string, and where is it a dictionary?
