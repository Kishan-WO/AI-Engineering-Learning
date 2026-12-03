# Revision, Day 6: reliability, cost and provider abstraction

15 questions with answers: **7 technical** (T) and **8 decision-based** (D). The code is in **`ai-service`**; the log of the day is `ai-service/notes/day-6/01-reliability-cost-and-providers.md`.

## How I answer
| Kind | Shape of a good answer |
|---|---|
| **Technical** | 1. the direct answer in one sentence → 2. a tiny example → 3. the mistake it prevents |
| **Decision** | 1. what I chose → 2. why → 3. what it costs → 4. when I would choose differently |

**Looking up the code:** each question has a table of files and line numbers. Click a link, or open the file, press `Ctrl+G` and type the line number. Line numbers are for the **`main` branch as of 3 December 2026**; later days added things (tracing on Day 15). Links into `ai-service` work on my PC, not on GitHub.

**For test practice:** read only the question, answer aloud in under a minute, then compare. Mark each one: ✅ knew it, 🟡 partly, ❌ no.

**The one picture to remember:**
```
Fallback( Retrying( Limited( Accounting( adapter ) ) ) ,  the same for the second backend )
```

---

## Technical questions

### T1. How is your model layer abstracted from the providers?

**Look here:**

| File and lines | What to look at |
|---|---|
| [llm_types.py:188-209](../../ai-service/src/ai_service/services/llm_types.py#L188-L209) | the `LLMClient` protocol: `generate`, `stream`, `generate_structured` |
| [llm_types.py:106-147](../../ai-service/src/ai_service/services/llm_types.py#L106-L147) | my own request, usage and response types |
| [llm.py:138-177](../../ai-service/src/ai_service/services/llm.py#L138-L177) | building an adapter per backend |

**Answer:** The app speaks only to **my own interface and types**. The two SDKs are imported only in the adapter files. A `Protocol` means a class fits if it has the right methods; it need not inherit.
**Why it matters:** tests use a fake, and a new provider is one adapter.

### T2. How do you decide which errors to retry and which to send to a fallback?

**Look here:**

| File and lines | What to look at |
|---|---|
| [llm_types.py:24-41](../../ai-service/src/ai_service/services/llm_types.py#L24-L41) | `retryable` and `fallback_ok` |
| [llm_types.py:43-82](../../ai-service/src/ai_service/services/llm_types.py#L43-L82) | the error classes |
| [llm_openai.py:76-97](../../ai-service/src/ai_service/services/llm_openai.py#L76-L97) | mapping SDK errors to mine |

**Answer:** Each error type carries two flags, so callers never look at HTTP codes.

| Error | Retry | Fallback |
|---|---|---|
| rate limit 429, 5xx/529, timeout, connection | yes | yes |
| daily quota used up | **no** | yes |
| wrong key, bad request, context too long | no | no |

**Reason:** waiting cannot fix a wrong key; another provider can answer when a daily quota is gone.

### T3. Explain your retry policy.

**Look here:**

| File and lines | What to look at |
|---|---|
| [llm_wrappers.py:132-146](../../ai-service/src/ai_service/services/llm_wrappers.py#L132-L146) | attempts, delays, a total time budget |
| [llm_wrappers.py:167-186](../../ai-service/src/ai_service/services/llm_wrappers.py#L167-L186) | full jitter, `retry-after`, giving up |
| [llm_openai.py:56-73](../../ai-service/src/ai_service/services/llm_openai.py#L56-L73) | reading Gemini's wait time from the error text |
| [test_llm_wrappers.py:156](../../ai-service/tests/test_llm_wrappers.py#L156) | `retry-after` is obeyed |

**Answer:** Up to 3 tries. The wait is a random value up to `base × 2^(attempt−1)`, capped. If the provider says how long to wait, I wait at least that. If the next wait would pass the **total budget** (90 s), I give up.
**Why jitter:** many clients that failed together do not retry together.

### T4. What are your two kinds of limit, and why does the rate limiter need no lock?

**Look here:**

| File and lines | What to look at |
|---|---|
| [llm_wrappers.py:59-87](../../ai-service/src/ai_service/services/llm_wrappers.py#L59-L87) | the sliding window of one minute |
| [llm_wrappers.py:90-126](../../ai-service/src/ai_service/services/llm_wrappers.py#L90-L126) | a semaphore, held for a whole stream |
| [test_llm_wrappers.py:261](../../ai-service/tests/test_llm_wrappers.py#L261) | at most N calls at once |

**Answer:** A **semaphore** limits calls in flight; a **sliding window** limits calls started per minute. No lock is needed in the window because asyncio only switches tasks at an `await`, and there is none between checking the count and adding the entry. After sleeping, the loop checks again.
**Honest limit:** this works inside **one process**. With several servers the count must live somewhere shared, such as Redis.

### T5. How do you compute the cost of a call?

**Look here:**

| File and lines | What to look at |
|---|---|
| [llm_types.py:114-130](../../ai-service/src/ai_service/services/llm_types.py#L114-L130) | one `Usage` shape: new input, output, cache read, cache write |
| [llm_openai.py:105-118](../../ai-service/src/ai_service/services/llm_openai.py#L105-L118) | cached part subtracted; thinking tokens counted |
| [llm_cost.py:13-26](../../ai-service/src/ai_service/services/llm_cost.py#L13-L26) | tokens × price, in `Decimal` |
| [config.py:172-180](../../ai-service/src/ai_service/core/config.py#L172-L180) | the price table in the settings |

**Answer:** `(new input × input price + output × output price + cache read × cache price + cache write × price) / 1,000,000`.
**The trap:** OpenAI-style `prompt_tokens` **includes** the cached part; Anthropic's `input_tokens` does not. Without normalising, cached input is billed twice on one of them.
**Rule:** unknown usage or price gives `null`, never 0.

### T6. What is prompt caching, and what did you measure?

**Look here:**

| File and lines | What to look at |
|---|---|
| [chat.py:71-78](../../ai-service/src/ai_service/api/v1/chat.py#L71-L78) | stable part first, new message last |
| [llm_anthropic.py:96-104](../../ai-service/src/ai_service/services/llm_anthropic.py#L96-L104) | Anthropic needs `cache_control` marked |
| [01-reliability-cost-and-providers.md:58](../../ai-service/notes/day-6/01-reliability-cost-and-providers.md#L58) | my numbers |

**Answer:** The provider reuses the work for an identical **beginning** of the prompt and charges less for it.
**Measured:** with a system prompt of about 3.5K tokens, nothing was ever cached. With about 4.8K, from turn 2 about **2,030 tokens** were read from the cache (about 40%) and a turn cost about **30% less**.
**Caveat:** it is best effort, and the minimum size depends on the model.

### T7. How can a stream be retried at all?

**Look here:**

| File and lines | What to look at |
|---|---|
| [llm_wrappers.py:37-48](../../ai-service/src/ai_service/services/llm_wrappers.py#L37-L48) | `_prime`: read up to the first real event |
| [llm_wrappers.py:209-232](../../ai-service/src/ai_service/services/llm_wrappers.py#L209-L232) | retry only inside that window |
| [test_llm_wrappers.py:188](../../ai-service/tests/test_llm_wrappers.py#L188) | no retry after text was sent |

**Answer:** Only **before the first text**. I read ahead until the first event that is not `StreamStart`; errors up to there can be retried. After that the user has seen words, and starting again would show them twice, so the honest answer is an `error` event.

---

## Decision-based questions

### D1. Why did you build your own client layer instead of calling the SDK, or using a framework?

**Look here:**

| File and lines | What to look at |
|---|---|
| [llm.py:94-136](../../ai-service/src/ai_service/services/llm.py#L94-L136) | the registry builds the stack |
| [test_llm_registry.py:46](../../ai-service/tests/test_llm_registry.py#L46) | a fallback wraps the primary |

- **Choice:** one interface, thin adapters, behaviour as wrappers that are clients themselves.
- **Why:** retry, limits, fallback and cost are written **once** for every provider and feature, and each layer is tested alone with a scripted client.
- **Cost:** I maintain it; provider-only features need an extension.
- **When a library:** many providers or fast-changing features, if I can still control retries and see every call.

### D2. Why is the order Fallback, Retry, Limit, Accounting?

**Look here:**

| File and lines | What to look at |
|---|---|
| [llm.py:109-136](../../ai-service/src/ai_service/services/llm.py#L109-L136) | building from the inside out |

- **Accounting is closest to the provider:** every real call, each retry and fallback, is its own row. Otherwise I would pay for calls I cannot see.
- **Limits are inside the retry:** every attempt counts against the rate limit.
- **Fallback is outermost:** it acts only after the first backend's retries are used up.
- **If swapped:** limits outside retry would let retries break the rate limit.

### D3. Why did you turn off the SDK's own retries?

**Look here:**

| File and lines | What to look at |
|---|---|
| [llm.py:141-155](../../ai-service/src/ai_service/services/llm.py#L141-L155) | `max_retries=0` and the timeout |
| [test_llm_registry.py:37](../../ai-service/tests/test_llm_registry.py#L37) | tested |

- **Choice:** exactly one retry layer, mine.
- **Why:** with both on, 3 × 3 calls would happen, and the waiting time multiplies. On Day 5 a stuck call ran for **182 s** that way.
- **Cost:** I must handle what the SDK did silently, such as `retry-after`.

### D4. Gemini answers 429. Do you always retry?

**Look here:**

| File and lines | What to look at |
|---|---|
| [llm_openai.py:53](../../ai-service/src/ai_service/services/llm_openai.py#L53) | the words that mean a daily limit |
| [llm_openai.py:86-89](../../ai-service/src/ai_service/services/llm_openai.py#L86-L89) | quota or rate limit |
| [test_llm_wrappers.py:218](../../ai-service/tests/test_llm_wrappers.py#L218) | a quota error moves to the next backend |

- **Choice:** a **per-minute** limit is retried; a **daily** quota is not, but may go to the fallback.
- **Why this is subtle:** the free tier says "you exceeded your current quota" even for a per-minute limit. I tell them apart by "per day" in the text.
- **Real test:** 25 requests at once on a 15-per-minute tier: first 19 answered and 6 failed; after reading the wait time from the message, **25 of 25** answered in 75 s.
- **Weakness:** matching text is fragile; the provider can change its wording.

### D5. A burst of requests gave 500 errors although the model was fine. What was it?

**Look here:**

| File and lines | What to look at |
|---|---|
| [extract.py:31-34](../../ai-service/src/ai_service/api/v1/extract.py#L31-L34) | give the connection back before calling the model |
| [chat.py:67-69](../../ai-service/src/ai_service/api/v1/chat.py#L67-L69) | the same in chat |
| [test_extract.py:218](../../ai-service/tests/test_extract.py#L218) | a test that fails without it |

- **Cause:** authentication left a transaction open, so each request **held a database connection while waiting for the model**. 25 requests, a pool of 15: ten `500`s.
- **Fix:** `commit()` right after authentication.
- **Rule:** never hold a database connection across a slow external call.
- **How to say it in an interview:** "I found it by load, not by reading the code."

### D6. How do you log cost, and what must never happen?

**Look here:**

| File and lines | What to look at |
|---|---|
| [llm_call.py:25-59](../../ai-service/src/ai_service/db/models/llm_call.py#L25-L59) | one row per provider call; indexes |
| [llm_accounting.py:297-304](../../ai-service/src/ai_service/services/llm_accounting.py#L297-L304) | saving the row cannot fail the request |

- **Choices:** money as `Decimal` and `NUMERIC(14,8)`; foreign keys `SET NULL`; `NULL` for unknown.
- **Why:** floats lose money in rounding; deleting a user must not delete the cost history.
- **Must never:** accounting must not break the request it measures.
- **Limit:** the price table is mine and can be outdated; on the free tier the figure is what the paid tier would charge.

### D7. The provider already forces a JSON schema. Why add your own checks?

**Look here:**

| File and lines | What to look at |
|---|---|
| [extract.py:51-88](../../ai-service/src/ai_service/schemas/extract.py#L51-L88) | the sanity checks |
| [01-reliability-cost-and-providers.md:70](../../ai-service/notes/day-6/01-reliability-cost-and-providers.md#L70) | the 50 messy inputs |

| 50 inputs | valid | repaired | refused | failed | wrong field inside a "valid" answer |
|---|---|---|---|---|---|
| hosted, schema only | 45 | 0 | 5 | 0 | 2 |
| hosted, with checks | 44 | 1 | 5 | 0 | 2 |
| local, schema only | 44 | 0 | 5 | 1 | **32** |
| local, with checks | 10 | 0 | 5 | **35** | 5 |

- **Why:** with the schema alone, nothing ever needed a repair, and the small model's nonsense passed.
- **Trade-off:** checks turn wrong answers into clear failures. Fewer "successes", but honest ones.
- **Limit:** a believable invented value still passes.

### D8. How would you reduce the cost of chat?

**Look here:**

| File and lines | What to look at |
|---|---|
| [chat_service.py:33-39](../../ai-service/src/ai_service/services/chat_service.py#L33-L39) | a long, stable system prompt first |
| [chat_service.py:102-116](../../ai-service/src/ai_service/services/chat_service.py#L102-L116) | only the last messages |
| [llm.py:127-134](../../ai-service/src/ai_service/services/llm.py#L127-L134) | limits per backend |

- **In order:** cap the history; keep the prefix stable so it is cached; use the smallest model that passes my tests; cap output tokens; watch the cost per feature in `llm_calls`.
- **Evidence:** caching gave about 30% per turn on a prompt above the minimum size.
- **Careful:** padding a prompt only to reach the caching minimum can cost more than it saves. I count before and after.

---

## Quick revision card
| Topic | One line to remember |
|---|---|
| Layers | Fallback, Retry, Limit, Accounting, adapter |
| Errors | two flags: `retryable`, `fallback_ok` |
| Retry | full jitter, obey `retry-after`, total budget |
| SDK retries | off, one layer only |
| Stream | retry only before the first text |
| Cost | normalise usage; `Decimal`; `null` if unknown |
| Caching | stable beginning, above a minimum size |
| Pool bug | no database connection across a model call |
| Schema | gives shape, not sense |
| Limits | per process only |
