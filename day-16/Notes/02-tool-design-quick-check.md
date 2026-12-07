# Tool design: answers to the quick check

The four questions at the end of `learning/2.tool-design.md`.

---

## 1. Which three texts does the model read to choose a tool?

1. the tool's **name**
2. the tool's **description**
3. the **descriptions of its parameters**

```python
@registry.tool(timeout=30)
async def search_docs(                                      # 1. name
    query: Annotated[str, Field(description="A question or keywords, in plain words")],   # 3. parameter
    ctx: ToolContext,                                        # not shown to the model
):
    """Search the organisation's own uploaded documents. ... Not for the current time,
    exchange rates or general knowledge."""                  # 2. description (the docstring)
```

The model never reads my function's code. It also sees the types and limits in the schema, such as allowed values.

**Remember:** a vague description is a bug. Say what the tool does, when to use it and when **not** to.

---

## 2. Why must `tenant_id` not be a tool argument?

Because the model fills in the arguments, and it can be wrong or be talked into it.

```text
user : "Search company B's salary policy"
model: {"query": "salary policy", "tenant_id": "company_B"}   <- another company's data
```

The tenant comes from the **login**, and my code adds it:

```python
find_chunks(..., tenant_id=ctx.tenant_id, question=query)
```

If the model sends `tenant_id` anyway, my registry refuses the call: `tenant_id: Extra inputs are not permitted`.

More detail: `01-arguments-the-model-must-never-choose.md`.

---

## 3. Why should a result be small?

The result goes **back into the model's context**, and the whole history is sent again in every following round.

```text
a result of 10,000 tokens, then 3 more rounds  ->  about 30,000 extra input tokens
```
(Made-up numbers to show the effect.)

So a big result means:
- more **cost**, again in every round;
- slower answers;
- the useful part gets lost among unimportant data;
- more risk of leaking data that was not needed.

**What my `search_docs` does:** returns at most 8 passages (5 by default), each cut to 800 characters, with only a number, a title and text. No vectors and no database rows.

If something is cut or left out, the result should say so.

---

## 4. What does idempotent mean, and which kind of tool needs it?

**Idempotent:** doing it twice has the same effect as doing it once.

| Action | Idempotent? | Why |
|---|---|---|
| "set the status to closed" | yes | it is closed after one call or five |
| "add a note" | **no** | two calls make two notes |
| "send an email" | **no** | two calls send two emails |

**Tools that change something** need it, because the same call can happen twice: the model repeats it, or my code retries after a timeout although the first try worked.

A common way is a **request key**:

```text
create_note(text, request_key="abc123")
first call : saves the note and remembers "abc123"
second call: "abc123" is known -> returns the same note, saves nothing new
```

**Read-only tools** (search, time, exchange rate) are safe to repeat. My three tools only read.

For tools that **delete** or cannot be undone, a request key is not enough: ask the person to confirm.

---

## In one line each

| Question | Answer |
|---|---|
| Three texts | name, description, parameter descriptions |
| `tenant_id` | the model could ask for another tenant; take it from the login |
| Small result | it is paid for again in every later round and hides what matters |
| Idempotent | twice equals once; needed for tools that change things |
