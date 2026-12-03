# Revision, Day 15: observability, tracing and debugging with Langfuse

15 questions: 8 technical (T) and 7 decision-based (D).

## How I answer

| Type | Shape of the answer |
|---|---|
| Technical | 1. the direct answer in one sentence → 2. tiny example → 3. the mistake it prevents |
| Decision | 1. what I chose → 2. why (with the number) → 3. what it costs → 4. when I would choose differently |

**Looking up the code:** open the file from the table and press `Ctrl+G` to jump to the line. Line numbers are as of 3 Dec 2026 on `main`. The links into `ai-service` work on my PC, not on GitHub. The dashboard itself lives in Langfuse, not in the repository.

**For test practice:** cover the answer, say mine out loud, then mark it ✅ got it, 🟡 half, ❌ missed.

---

## Technical questions

### T1. What are a trace, a span and a generation?

**Look here:**

| File and lines | What to look at |
|---|---|
| [1.tracing.md:5-47](../day-15/learning/1.tracing.md#L5-L47) | traces, spans, what to attach |
| [01-one-request-as-a-trace.md:5-48](../day-15/Notes/01-one-request-as-a-trace.md#L5-L48) | one `/ask` as a tree |

**Answer:** a **trace** is the whole story of one request. A **span** is one timed step inside it, with a parent. A **generation** is a span for a model call, with model, tokens and cost. Langfuse calls all of them **observations**.

```text
POST /api/v1/ask
  embedding
  retrieval
  llm stream      (generation)
```

**Why:** logs tell me that something was slow; a trace tells me **which step**.

### T2. Where are the spans created in your app?

**Look here:**

| File and lines | What to look at |
|---|---|
| [middlewares.py:29-31](../../ai-service/src/ai_service/core/middlewares.py#L29-L31) | which requests are traced |
| [middlewares.py:77-85](../../ai-service/src/ai_service/core/middlewares.py#L77-L85) | the root span |
| [retrieval.py:135-150](../../ai-service/src/ai_service/services/retrieval.py#L135-L150) | `@traced` on retrieval |
| [llm_accounting.py:133-137](../../ai-service/src/ai_service/services/llm_accounting.py#L133-L137) | the generation span |
| [tracing.py:245-275](../../ai-service/src/ai_service/core/tracing.py#L245-L275) | the decorator |

**Answer:** a root span in the middleware for `POST` ask, chat and extract; `embedding`, `retrieval` and `rerank` through a decorator; one generation span in the accounting layer for **every real provider call**.

**Why that layer:** every feature calls the model through it, so a retry or a fallback shows as one more span.

**Honest gap:** `/chat` and `/extract` have only the root and the model spans, and I have not checked them with live traces.

### T3. What does "fail open" mean for tracing, and how is it done?

**Look here:**

| File and lines | What to look at |
|---|---|
| [tracing.py:29-49](../../ai-service/src/ai_service/core/tracing.py#L29-L49) | warn once; a span that may do nothing |
| [tracing.py:108-147](../../ai-service/src/ai_service/core/tracing.py#L108-L147) | the context manager |
| [tracing.py:198-221](../../ai-service/src/ai_service/core/tracing.py#L198-L221) | off without a switch or keys |
| [test_tracing.py:158-181](../../ai-service/tests/test_tracing.py#L158-L181) | a broken SDK never breaks the block |

**Answer:** tracing may never break or slow a request. Every SDK call is inside `try`, the first failure of each kind is logged once, spans are sent from a background thread (20 spans cost 4 ms with the server unreachable), and the app flushes at shutdown.

**Important detail:** the exception of **my** code is not swallowed. The span gets `ERROR` with the exception's **type name only**.

**Why only the type:** a message can contain user text or a key.

### T4. How does the user id get onto every span, including a streamed answer?

**Look here:**

| File and lines | What to look at |
|---|---|
| [deps.py:63-79](../../ai-service/src/ai_service/api/deps.py#L63-L79) | `trace_user`, a dependency with `yield` |
| [tracing.py:149-179](../../ai-service/src/ai_service/core/tracing.py#L149-L179) | `attributes` |
| [ask.py:37](../../ai-service/src/ai_service/api/v1/ask.py#L37) | applied to the whole router |

**Answer:** a context manager that passes user, conversation and tenant to all spans made inside it, used by a FastAPI dependency with `yield`. Such a dependency is left only when the response is finished, so the stream is inside it.

**The bug I had:** I entered the context manager and never left it, and the user appeared only on the root span.

### T5. What does a generation span record, and where does the cost come from?

**Look here:**

| File and lines | What to look at |
|---|---|
| [llm_tracing.py:14-38](../../ai-service/src/ai_service/services/llm_tracing.py#L14-L38) | input, model, prompt version |
| [llm_tracing.py:41-80](../../ai-service/src/ai_service/services/llm_tracing.py#L41-L80) | output, tokens, cost, first token, errors |
| [README.md:111-133](../../ai-service/notes/day-15/README.md#L111-L133) | a real run |

**Answer:** the messages and the answer (cut to 6,000 characters), model, feature, prompt name and version, token usage including cache reads, cost, time of the first token, and for a failure the error **kind**.

```text
900 x 0.25 + 12 x 1.50 + 400 x 0.025   (USD per million)   = 0.000253
```

**The cost is from my own price table**, so a wrong table gives a wrong dashboard.

### T6. Why is a streamed answer harder to trace?

**Look here:**

| File and lines | What to look at |
|---|---|
| [tracing.py:51-75](../../ai-service/src/ai_service/core/tracing.py#L51-L75) | `OpenSpan`, ended by hand |
| [tracing.py:93-102](../../ai-service/src/ai_service/core/tracing.py#L93-L102) | `start` |
| [llm_accounting.py:144-150](../../ai-service/src/ai_service/services/llm_accounting.py#L144-L150) | collecting the text and the first token |
| [1.tracing.md:55-63](../day-15/learning/1.tracing.md#L55-L63) | where traces go wrong |

**Answer:** a `with` block would end at the first byte, and a context cannot be held across the yields of a generator. So I start the span, collect the pieces, record the first token time, and end it in `finally`, also when the client leaves.

**The mistake it prevents:** a 20 second stream showing as 300 ms, or a span that never ends.

### T7. How is the refusal rate measured?

**Look here:**

| File and lines | What to look at |
|---|---|
| [llm_tracing.py:83-95](../../ai-service/src/ai_service/services/llm_tracing.py#L83-L95) | `_score_refusal` |
| [test_llm_accounting.py:367-405](../../ai-service/tests/test_llm_accounting.py#L367-L405) | the cases |
| [README.md:199-213](../../ai-service/notes/day-15/README.md#L199-L213) | the rules and the reasons |

**Answer:** the app adds a **boolean score** `refusal` to the streamed `/ask` answer: 1 when the stripped answer is **exactly** the refusal sentence. The average of the score is the rate.

**Why the app, not Langfuse:** Langfuse cannot know which sentence means "I don't know".

**Not scored:** the rewrite call, other features, failed calls, and refusals without a model call.

### T8. What is p95, and what does your dashboard show?

**Look here:**

| File and lines | What to look at |
|---|---|
| [2.monitoring.md:18-55](../day-15/learning/2.monitoring.md#L18-L55) | latency, errors, refusals |
| [README.md:172-192](../../ai-service/notes/day-15/README.md#L172-L192) | the widgets and settings |
| [decisions.md:109](../../ai-service/decisions.md#L109) | item 77, the rules |

**Answer:** p95 is the time that 95 of 100 requests stay under. It shows the slow tail that an average hides.

| Widget | Shows |
|---|---|
| p95 latency by name | each stage |
| cost per query | average over successful model calls |
| model calls ok against error | provider trouble |
| requests ok against error | what users see |
| refusal rate | average of the score |

**Say honestly:** with a handful of requests, p95 is nearly the maximum.

---

## Decision-based questions

### D1. Why Langfuse, self-hosted, and what went wrong with it?

**Look here:**

| File and lines | What to look at |
|---|---|
| [decisions.md:105-106](../../ai-service/decisions.md#L105-L106) | items 73 and 74 |
| [tracing.py:215-217](../../ai-service/src/ai_service/core/tracing.py#L215-L217) | its own tracer provider |
| [docker-compose.override.yml:1-16](../../ai-service/infra/langfuse/docker-compose.override.yml#L1-L16) | my port settings, localhost only |

**Decision:** Langfuse on my PC, in its own Compose project.

**Why:** traces hold prompts and retrieved text, which stay on my machine, and it knows model calls.

**The problem:** FastAPI makes its own OpenTelemetry spans. With Langfuse as the global provider they sat between mine, were dropped, and the tree broke. The client now has its **own** provider.

**Cost:** six containers to run and keep updated.

**When hosted:** a team that needs shared access; then masking of the content is decided first.

### D2. You put prompts and retrieved text into traces. Is that safe?

**Look here:**

| File and lines | What to look at |
|---|---|
| [decisions.md:107](../../ai-service/decisions.md#L107) | item 75 |
| [tracing.py:85-91](../../ai-service/src/ai_service/core/tracing.py#L85-L91) | cut, or only the size |
| [rerank.py:69-76](../../ai-service/src/ai_service/services/rerank.py#L69-L76) | ids and scores, never chunk text |

**Decision:** retrieval spans hold ids, positions and scores only; the generation span holds the messages and the answer, cut to 6,000 characters.

**Why:** without the model's input a bad answer cannot be explained.

**Risk to name:** that input contains document text, chat history and the user's question. It is acceptable only because my Langfuse listens on `127.0.0.1`. `LANGFUSE_RECORD_PROMPTS=false` replaces the content with its size.

**Before sharing it:** masking, access control and a retention period.

### D3. Why build a dashboard instead of a report script?

**Look here:**

| File and lines | What to look at |
|---|---|
| [README.md:172-192](../../ai-service/notes/day-15/README.md#L172-L192) | how I built it, and the filter lesson |
| [README.md:230-241](../../ai-service/notes/day-15/README.md#L230-L241) | the refusal widget |

**Decision:** the Langfuse dashboard.

**Why:** I can open it and explain each number, and it updates by itself.

**What I learned:** filters matter more than metrics. Cost per query was $0.00028, then $0.000311, then **$0.000467** as I excluded test traces and then failed calls.

**Cost:** the dashboard is not in git, and a boolean breakdown showed 2 or 5 scores when there were 9. I do not know why, so the refusal tile is a plain average.

**Rule:** compare a new chart with a number from another source.

### D4. What did the first real traces tell you, and what would you change?

**Look here:**

| File and lines | What to look at |
|---|---|
| [README.md:144-171](../../ai-service/notes/day-15/README.md#L144-L171) | 12 requests, stage by stage |
| [decisions.md:110](../../ai-service/decisions.md#L110) | item 78 |

| Finding | Value |
|---|---|
| requests needing a retry | 6 of 12 (4 overloaded, 2 timeouts) |
| embedding | 0.5 to 0.9 s |
| retrieval | 0.2 to 0.7 s |
| two slowest requests | about 64 s: a **60 s timeout** and a fast retry |

**Answer:** the slowness was the model, not my search.

**The change I would test:** a shorter wait for the **first token** before retrying. **Not decided**, because cutting too early would retry answers that were only slow and cost tokens twice.

**Limit:** 12 questions I chose, one run, free tier.

### D5. Model calls failed 33% of the time but requests 0%. Which is your error rate?

**Look here:**

| File and lines | What to look at |
|---|---|
| [README.md:178-198](../../ai-service/notes/day-15/README.md#L178-L198) | both widgets, and three forced failures |
| [middlewares.py:107-111](../../ai-service/src/ai_service/core/middlewares.py#L107-L111) | a request is an error from status 500 |

**Answer:** both, for different questions. **Requests** show what users get; **model calls** show the provider's health and hidden waiting.

| | 12 requests, 18 model calls |
|---|---|
| model calls failed | 6 (33%) |
| requests failed | 0 |

**Why report both:** retries hide failures from users but not the waiting time.

**Test of the chart:** I forced three failures with a wrong key on a temporary server; all three showed as 502 requests and `BadRequestError` calls.

### D6. Tell me about a bad answer you debugged from a trace.

**Look here:**

| File and lines | What to look at |
|---|---|
| [README.md:270-300](../../ai-service/notes/day-15/README.md#L270-L300) | the drill on question L1 |
| [02-debugging-runbook.md:15-42](../day-15/Notes/02-debugging-runbook.md#L15-L42) | the order to look, root-cause classes |
| [decisions.md:112](../../ai-service/decisions.md#L112) | item 80 |

**Story:** "How do I define a path parameter in FastAPI?" was refused although the corpus has the answer.

| Step | What the trace showed |
|---|---|
| request | 2.59 s, no error, no retry |
| retrieval | right **page**, but only chunk 17 ("OpenAPI support") |
| model | refused, which was correct for what it got |

**Root cause:** retrieval brought the right document and the wrong piece. The answer is in chunk 0, which is short and was not in the 5 sources.

**Fix to try (not built):** put the page title and section path into each chunk's embedded text, or add the page's opening chunk. Keep it only if recall@5 does not drop.

**Gap found:** the retrieval span has no titles, so I had to read them from the model's input.

### D7. How do real failures get back into your evaluation?

**Look here:**

| File and lines | What to look at |
|---|---|
| [README.md:250-269](../../ai-service/notes/day-15/README.md#L250-L269) | five new items |
| [decisions.md:111](../../ai-service/decisions.md#L111) | item 79 |
| [3.tools-and-langfuse.md:49-66](../day-15/learning/3.tools-and-langfuse.md#L49-L66) | from a bad trace to a golden item |

**Answer:** a bad trace becomes a **development** item with an expected answer, key points and quotes, checked against the corpus. I added `F01` to `F05` from 12 new questions: the page that answers existed but was not in the 5 sources.

**Honest points:** two of the five are only partly wrong answers; the items were drafted for me and approved by me; they have **no score yet**, and the Day 14 numbers belong to the 60 item set. The set is now 65.

**Why dev, not held out:** I will tune on them.

---

## Quick revision card

| Topic | One line |
|---|---|
| Trace | one request; spans are steps; generations are model calls |
| Spans | middleware root, decorators on stages, accounting for model calls |
| Fail open | tracing never breaks or slows a request |
| Attributes | a `yield` dependency keeps the user on streamed spans |
| Content | ids in retrieval; text in generation, cut, local only |
| Refusal | boolean score, exact sentence |
| Dashboard | p95, cost, two error rates, refusal rate |
| First traces | 6 of 12 retried; the model was the slow part |
| Drill | right page, wrong chunk |
| Loop | real failure, new dev item |
