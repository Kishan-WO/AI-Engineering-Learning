# `tool_choice`: how free is the model?

Goes with `learning/3.tool-choice-and-parallel-calls.md`, section 1.

## What I asked
"Explain this":

| Meaning | OpenAI style | Anthropic style | Use it when |
|---|---|---|---|
| the model decides | `"auto"` | `{"type": "auto"}` | normal chat |
| it must call some tool | `"required"` | `{"type": "any"}` | the answer must come from a tool |
| it must call this tool | `{"type": "function", "function": {"name": "x"}}` | `{"type": "tool", "name": "x"}` | structured output |
| no tools | `"none"` | `{"type": "none"}` | the last round: "answer now" |

## The short answer
When I send tools to the model, `tool_choice` says **whether it may, must or must not use them**. The two style columns are the same four ideas written in two providers' formats.

Think of telling an employee about a calculator:

| `tool_choice` | What I am saying |
|---|---|
| auto | "Use it if you need it." |
| required / any | "You must use one of your tools." |
| a named tool | "Use the calculator, nothing else." |
| none | "Put the tools down and answer." |

## 1. auto: the model decides
```text
"What time is it in India?"  -> calls get_current_time
"Say hello"                  -> just answers, no tool
```
The normal setting. **Risk:** it may skip a tool and answer from memory.

## 2. required / any: some tool, its choice
```text
"What is our leave policy?"  -> it must call something, for example search_docs
```
Use it when an answer from memory would be wrong.

**Traps:**
- "Say hello" would also force a tool call.
- If this stays on in **every** round, the model can never give a final answer. Force only in the first round, then go back to auto.

## 3. A named tool: exactly this one
```text
tool_choice = this tool "x"  -> it must call x
```
The common use is **structured output**: the "tool" is only a schema, and the arguments the model fills in **are** the answer. Nothing is executed.

```text
tool "enquiry" with fields name, course, budget
model "calls" it  ->  {"name": "Asha", "course": "python", "budget": 15000}
```

## 4. none: answer in words
```text
the model has the results it got so far  ->  it must write the answer now
```
Use it in the last allowed round, so a loop cannot go on for ever.

## How my code uses it
I use only **auto** and **none** in the tool loop, and a **named tool** for structured output.

```python
# llm_openai.py
"tool_choice": "auto" if request.allow_tool_calls else "none",
```
```python
# loop.py
may_call = rounds < max_rounds       # CHAT_TOOL_MAX_ROUNDS, default 4
```

```text
round 1..4 : auto   -> the model may call tools
after that : none   -> it must answer in text
```

If a model still asks for a tool after `none`, my loop does not run it. It returns the text, or a fixed "I could not finish this answer" message, with the stop reason `max_rounds`.

My Anthropic adapter uses the named tool for structured output:
```python
args["tool_choice"] = {"type": "tool", "name": schema_name}
```

**Not used:** `required` / `any`.

Code: [loop.py, lines 67-86](../../../ai-service/src/ai_service/services/tools/loop.py#L67-L86), [llm_openai.py, line 135](../../../ai-service/src/ai_service/services/llm_openai.py#L135), [llm_anthropic.py, line 214](../../../ai-service/src/ai_service/services/llm_anthropic.py#L214).

## Quick check
- Which setting lets the model answer without any tool, and which one forbids tools?
- Why must `required` not stay on in every round?
- In structured output with a forced tool, what gets executed?
- What does my loop do in the round after the maximum?
