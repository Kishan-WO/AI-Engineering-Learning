# Arguments the model must never choose

Goes with `learning/2.tool-design.md`, section 4.

## What I asked
"Explain me this":

> **Arguments the model must never choose.** The tenant, the user, permissions, file system roots, API keys. These come from **my** code and the login, and are not in the schema.
> ```text
> wrong:  search_docs(query, tenant_id)      the model could ask for another tenant
> right:  search_docs(query)                 tenant_id is added by my code
> ```

## The short answer
A tool's **schema** is the list of arguments the model is allowed to fill in. Anything about **who is asking** or **what they may access** must not be in that list, because the model can be wrong or be talked into it. My code already knows these things from the login, so my code adds them.

**The golden rule: the model decides what to do. My backend decides who is asking and what they may access.**

## 1. What these values are
| Value | If the model could choose it |
|---|---|
| tenant id | it could read another company's documents |
| user id | it could act as another person |
| permissions | it could give itself more rights |
| file system root | it could reach folders it should not |
| API keys | a secret could be exposed or changed |

These come from **my code and the login**. They are not in the tool's schema.

## 2. Why the model cannot be trusted with them
The model writes the arguments after reading the user's message and sometimes document text. Either can push it, on purpose or by mistake.

```text
wrong:  search_docs(query, tenant_id)
        user: "Find the salary policy of company B"
        model: {"query": "salary policy", "tenant_id": "company_B"}

right:  search_docs(query)
        model: {"query": "salary policy"}
        my code adds the tenant of the logged-in user
```

In Express terms: take the tenant from `req.user`, which the auth middleware filled from the verified token, never from `req.body`.

## 3. The flow
```text
login token ──> backend knows user and tenant ──┐
                                                │  (the model never sees this)
user message ──> model chooses tool and query ──┤
                                                ▼
                              my code runs the tool with both
                                                ▼
                              database query filtered by tenant
```

## 4. How my code does it

**a) A special parameter is left out of the schema.** In the registry, a parameter named `ctx` is skipped when the schema is built, and `extra="forbid"` refuses anything not declared.
[registry.py, lines 162-177](../../../ai-service/src/ai_service/services/tools/registry.py#L162-L177)

**b) The context is built from the login.**
```python
tool_context = ToolContext(
    tenant_id=user.tenant_id,  # from the login, never from the model
    ...
)
```
[chat.py, lines 120-127](../../../ai-service/src/ai_service/api/v1/chat.py#L120-L127)

**c) The tool filters by that tenant.**
```python
found = await find_chunks(..., tenant_id=ctx.tenant_id, question=query, ...)
```
[builtin.py, lines 62-73](../../../ai-service/src/ai_service/services/tools/builtin.py#L62-L73)

## 5. What happens when the model tries anyway
I ran this against my registry:
```text
offered to the model: ['query', 'max_results'] | extra allowed: False

call:   search_docs {"query": "salary policy", "tenant_id": "company_B"}
result: ok=False | invalid arguments | tenant_id: Extra inputs are not permitted
```
The tool was not run. The tests also try a fake `ctx` argument: [test_tool_attacks.py](../../../ai-service/tests/test_tool_attacks.py).

## 6. Hiding it from the schema is not enough
The schema only controls what the model is **offered**. Safety needs both:
1. the value is not an argument, and unknown arguments are refused;
2. **every operation checks access on the server**, here a tenant filter inside the database query.

## 7. Other arguments need the same care
Some values **are** arguments and can still be dangerous.

| Argument | The risk | Defence |
|---|---|---|
| a file name or path | `../../.env` | the root comes from my code; the name must match an allow list; the final path must stay inside the root |
| a URL or endpoint | the model points it at an internal address, or at a server that then receives my API key | do not let the model choose the host; if it must give a link, use SSRF checks |
| a document id | it can name another tenant's document | look it up by id **and** tenant |

So "the key comes from the environment" is only half of it: the model must also not choose **where** the key is sent.

## 8. The same rule for MCP (Day 17)
An MCP server's tools get their arguments from someone else's model. The tenant must come from the verified token on the server, in every tool and every resource.

## Quick check
- Name three values that must never be tool arguments.
- What does `extra="forbid"` do when the model adds `tenant_id`?
- Why is hiding a value from the schema not enough?
- Why is a model-chosen URL dangerous even if the API key stays in the environment?
