# Revision, Day 8: an intent router, a parallel chain and LangGraph

15 questions: 8 technical (T) and 7 decision-based (D).

## How I answer

| Type | Shape of the answer |
|---|---|
| Technical | 1. the direct answer in one sentence → 2. tiny example → 3. the mistake it prevents |
| Decision | 1. what I chose → 2. why (with the number) → 3. what it costs → 4. when I would choose differently |

**Looking up the code:** open the file from the table and press `Ctrl+G` to jump to the line. Line numbers are as of 3 Dec 2026 on `main`. The links into `ai-service` work on my PC, not on GitHub.

**For test practice:** cover the answer, say mine out loud, then mark it ✅ got it, 🟡 half, ❌ missed.

---

## Technical questions

### T1. Walk me through what happens to a message in my router.

**Look here:**

| File and lines | What to look at |
|---|---|
| [router_service.py:45-61](../../ai-service/src/ai_service/services/router_service.py#L45-L61) | the intents and the prompt names |
| [router_service.py:167-213](../../ai-service/src/ai_service/services/router_service.py#L167-L213) | rules, then the classifier |
| [router_service.py:222-257](../../ai-service/src/ai_service/services/router_service.py#L222-L257) | dispatch and the answer call |
| [route.py:51-60](../../ai-service/src/ai_service/api/v1/route.py#L51-L60) | which backend is small and which is large |

**Answer:** three steps.
1. **Rules:** a few regexes catch the clearest messages, with no model call.
2. **Classify:** otherwise the small model labels it with `classify_query` v5, capped at 20 tokens.
3. **Dispatch:** a known intent gets its own prompt (a slice of the handbook) on the small model; `unclear` goes to the large model with the full handbook.

**If the answer call fails:** a clean `502 LLM_UNAVAILABLE`, not a 500.

### T2. How does the rule-based fast path work, and where can it go wrong?

**Look here:**

| File and lines | What to look at |
|---|---|
| [router_service.py:66-77](../../ai-service/src/ai_service/services/router_service.py#L66-L77) | the four rules |
| [router_service.py:80-85](../../ai-service/src/ai_service/services/router_service.py#L80-L85) | first match wins |
| [gotchas.md:58](../../ai-service/gotchas.md#L58) | the greeting rule bug |

**Answer:** each rule is a regex with an intent. The first match wins; no match means "ask the model".

```text
"thanks!"                 -> other   (the whole message is a greeting)
"Hi, what are the fees?"  -> no rule -> classifier
"I was charged twice"     -> complaint
```

**Where it still goes wrong (I ran it):** `"Do you have no access restrictions for the lab?"` returns `complaint`, because the words `no access` appear. A rule reads words, not meaning, and a rule's answer is never checked by the model.

### T3. How is the classifier's reply turned into an intent?

**Look here:**

| File and lines | What to look at |
|---|---|
| [router_service.py:89-109](../../ai-service/src/ai_service/services/router_service.py#L89-L109) | `_parse_intent` |
| [classify_query/v5.md:14-20](../../ai-service/src/ai_service/prompts/classify_query/v5.md#L14-L20) | the `unclear` label and its rule |
| [test_router.py:111-125](../../ai-service/tests/test_router.py#L111-L125) | the parser test |

**Answer:** a `CATEGORY: <label>` line or a bare label is accepted. **Anything else is `unclear`.**

| Reply | Intent |
|---|---|
| `fees` | fees |
| `CATEGORY: fees` | fees |
| `Fees.` | unclear |
| `**fees**` | unclear |
| `I think fees` | unclear |

**The trade-off to say:** strict parsing never guesses, but a harmless full stop sends the request to the expensive model. Stripping punctuation and `*` before matching would be a cheap fix.

### T4. What is a map-reduce chain? Show it in my summariser.

**Look here:**

| File and lines | What to look at |
|---|---|
| [summarise_service.py:102-134](../../ai-service/src/ai_service/services/summarise_service.py#L102-L134) | one document, one call |
| [summarise_service.py:179-194](../../ai-service/src/ai_service/services/summarise_service.py#L179-L194) | map, then retry of the failed ones |
| [summarise_service.py:223-251](../../ai-service/src/ai_service/services/summarise_service.py#L223-L251) | reduce: one combine call |
| [3.parallel-execution.md:1-20](../day-8/learning/3.parallel-execution.md#L1-L20) | the idea |

**Answer:** **map** summarises every document on its own, in parallel; **reduce** combines the summaries (not the full documents) in one call.

**Why:** ten calls that do not depend on each other need not wait for each other.

**Limit:** the reduce step is a single call. With many documents the summaries would not fit; I would then combine in groups, which I did not build.

### T5. What does `return_exceptions=True` change in `asyncio.gather`?

**Look here:**

| File and lines | What to look at |
|---|---|
| [summarise_service.py:137-148](../../ai-service/src/ai_service/services/summarise_service.py#L137-L148) | `_map` |
| [summarise_service.py:196-204](../../ai-service/src/ai_service/services/summarise_service.py#L196-L204) | sort results from failures, re-raise bugs |
| [test_summarise.py:104-113](../../ai-service/tests/test_summarise.py#L104-L113) | one failure keeps the other nine |
| [gotchas.md:68](../../ai-service/gotchas.md#L68) | what the default does |

**Answer:** an exception comes back **as a result in its place** instead of being raised at once. The results stay in the input order.

**Without it:** the first exception is raised, I lose the finished summaries, and the other calls keep running unseen.

**The second half:** I must then check each result. A model error or timeout becomes a failed document; **any other exception is a bug and is raised**.

### T6. How do you limit concurrency, and how do you know the limit works?

**Look here:**

| File and lines | What to look at |
|---|---|
| [summarise_service.py:84-99](../../ai-service/src/ai_service/services/summarise_service.py#L84-L99) | the counter and `peak` |
| [summarise_service.py:125-131](../../ai-service/src/ai_service/services/summarise_service.py#L125-L131) | semaphore, then timeout |
| [test_summarise.py:90-101](../../ai-service/tests/test_summarise.py#L90-L101) | the limit and the speed tests |

**Answer:** an `asyncio.Semaphore(4)` around each call: only four can be inside at once. A counter records the highest number running together (`peak_in_flight`), so the limit is measured.

**Detail they like:** the timeout is **inside** the semaphore, so waiting for a free slot does not count against the call's time.

**Result:** sequential 25.74 s, limit of 4: 10.24 s. Not 4 times faster, because ten documents run in waves of 4, 4, 2 and the combine call comes after.

### T7. What are state, nodes and edges in LangGraph?

**Look here:**

| File and lines | What to look at |
|---|---|
| [router_graph.py:50-73](../../ai-service/src/ai_service/services/router_graph.py#L50-L73) | the state and the run's dependencies |
| [router_graph.py:88-117](../../ai-service/src/ai_service/services/router_graph.py#L88-L117) | two nodes |
| [router_graph.py:168-193](../../ai-service/src/ai_service/services/router_graph.py#L168-L193) | conditional edges and `compile` |
| [test_router_graph.py:115-129](../../ai-service/tests/test_router_graph.py#L115-L129) | pause and resume |

**Answer:**

| Word | Meaning | In my graph |
|---|---|---|
| State | the shared data | `RouterState` (a `TypedDict`) |
| Node | a function that returns only the keys it changes | `rules`, `classify`, `answer_known`, `answer_large` |
| Edge | what runs next | two conditional edges that read the intent |
| Checkpointer | saves the state, so a run can pause and continue | used in the pause test |

**Trap:** after a pause, `ainvoke(None, config, context=deps)` needs the same context again, otherwise the nodes have no clients.

### T8. Why can a thinking model's cost be under-counted?

**Look here:**

| File and lines | What to look at |
|---|---|
| [llm_openai.py:105-118](../../ai-service/src/ai_service/services/llm_openai.py#L105-L118) | `usage_from_openai` |
| [decisions.md:75](../../ai-service/decisions.md#L75) | item 50 |
| [router_service.py:160-163](../../ai-service/src/ai_service/services/router_service.py#L160-L163) | the larger cap for the large model |

**Answer:** the provider billed the thinking as output but left it out of `completion_tokens`. Seen live: prompt 8, completion 1, **total 49**.

```python
output = max(completion, total - prompt)     # 41, not 1
```

**Second effect:** thinking also uses up `max_tokens`. With a cap of 1,000, one answer spent 996 tokens and stopped mid-sentence, so the large model got its own cap of 2,000.

---

## Decision-based questions

### D1. Why a router at all? What did you gain and what did you pay?

**Look here:**

| File and lines | What to look at |
|---|---|
| [decisions.md:77-78](../../ai-service/decisions.md#L77-L78) | items 52 and 53 |
| [task-3-router-cost-and-latency.md:31-45](../day-8/Notes/task-3-router-cost-and-latency.md#L31-L45) | the summary table |

**Decision:** cheap model for clear intents, large model only for unclear ones.

| 14 queries, one run | Always large | Router |
|---|---|---|
| Cost per query | $0.003265 | $0.001504 (**53.9% cheaper**) |
| Median latency | 3.8 s | 4.63 s |
| p95 latency | 6.03 s | 8.07 s |
| Fact rubric | 0.893 | 0.893 |

**Cost of the choice:** slower, because classify and answer are two calls in a row.

**Honest limits:** 14 queries is a pilot, my own rubric, no repeat. The average quality is equal but differs per query. About 450 of the large model's 544 output tokens are thinking, which makes up most of the saving.

**When not:** a chat where one extra second matters more than a fraction of a cent.

### D2. How did you choose the small and the large model?

**Look here:**

| File and lines | What to look at |
|---|---|
| [decisions.md:71](../../ai-service/decisions.md#L71) | item 46 |
| [gotchas.md:61](../../ai-service/gotchas.md#L61) | the 270M model |
| [config.py:62-64](../../ai-service/src/ai_service/core/config.py#L62-L64) | the large model settings |

**Decision:** small `gemini-3.1-flash-lite`, large `gemini-3-flash-preview`.

**Why not the free local `gemma3:270m`:** 14 of 60 correct (23%), it answered `admission` 39 times, and 34 mistakes were a **confident wrong label** that would stay on the cheap path. `gemma-4-31b-it` gave a 503, then a 24 s reply of `<thought>` text.

**Point to say:** a valid label is not a sign of confidence.

**Cost:** the large model has 20 free requests a day, which limited the whole comparison.

### D3. The router scored 90 of 90. Do you trust it?

**Look here:**

| File and lines | What to look at |
|---|---|
| [decisions.md:76](../../ai-service/decisions.md#L76) | item 51 with the limits |
| [tasks-1-2-router-and-accuracy.md:35-50](../day-8/Notes/tasks-1-2-router-and-accuracy.md#L35-L50) | the table and what it does not prove |

**Answer:** not fully.
- I wrote the `unclear` definition **and** the six escalation queries, so they match each other.
- The 60 Day 7 cases have no `unclear` label, so only 6 queries test escalation.
- The queries are clear ones; a strong model does well on those.

**What would raise my trust:** borderline requests written and labelled by someone else, and real traffic.

### D4. What happens when documents fail? Why that policy?

**Look here:**

| File and lines | What to look at |
|---|---|
| [summarise_service.py:184-210](../../ai-service/src/ai_service/services/summarise_service.py#L184-L210) | retry once, then the limit |
| [summarise_service.py:223-229](../../ai-service/src/ai_service/services/summarise_service.py#L223-L229) | the overview must say what is missing |
| [decisions.md:82-83](../../ai-service/decisions.md#L82-L83) | items 57 and 58 |

**Decision:** retry only the failed ones once; continue with at most 2 failures and **say so**; more than 2, or none worked, stop before the combine call.

**Why:** nine good summaries are useful. An overview that silently misses a part is worse than an error.

**Proof:** with `d7` forced to fail: 12 calls, `d7` tried twice, the overview began "covers only 9 of 10 documents (failed: d7)".

**Cost:** "2" is a fixed number I picked, not measured. For a legal or financial summary I would allow **zero**.

### D5. The classifier call fails. What does the router do, and is that right?

**Look here:**

| File and lines | What to look at |
|---|---|
| [router_service.py:199-210](../../ai-service/src/ai_service/services/router_service.py#L199-L210) | a failed classify becomes `unclear` |
| [router_service.py:258-260](../../ai-service/src/ai_service/services/router_service.py#L258-L260) | a failed answer becomes a 502 |
| [test_router.py:226-257](../../ai-service/tests/test_router.py#L226-L257) | the fallback test |

**Decision:** treat it as `unclear` and answer with the large model.

**Why:** the user still gets an answer, and the large model with the full handbook can handle any intent.

**Cost:** if the small model is down, **every** request goes to the expensive model, which has a small quota. The cost saving disappears without an error.

**What I would add:** a metric or alert on the share of escalations, and a limit after which it fails fast.

### D6. Plain code or LangGraph?

**Look here:**

| File and lines | What to look at |
|---|---|
| [decisions.md:86-88](../../ai-service/decisions.md#L86-L88) | items 61 to 63 |
| [task-5-router-in-langgraph-and-comparison.md:19-29](../day-8/Notes/task-5-router-in-langgraph-and-comparison.md#L19-L29) | the comparison table |

**Decision:** the API keeps the plain `route()`.

| Measure | Plain | LangGraph |
|---|---|---|
| Lines of the flow | 119 | 145 |
| Own time per request | baseline | +1.5 to 2.6 ms |
| Traceback on failure | 2 frames | 10 frames |
| Extra packages | 0 | 20 (about 13.5 MB) |
| Import time | 0.56 s | 2.52 s |

**Why:** a straight flow with one branch gets nothing it needs from a graph.

**When differently:** a person's approval step, a loop, or state that must survive a restart. Pause and resume works in my test.

**Careful claim:** "no hidden prompts" is true for how I used it (my own client in the nodes), not for LangChain's model classes.

### D7. Why does `POST /summarise` take document ids and refuse long documents?

**Look here:**

| File and lines | What to look at |
|---|---|
| [summarise.py:12-28](../../ai-service/src/ai_service/schemas/summarise.py#L12-L28) | 1 to 20 ids, no duplicates, concurrency 1 to 8 |
| [summarise.py:49-64](../../ai-service/src/ai_service/api/v1/summarise.py#L49-L64) | tenant check, size limit, release the database |
| [summarise.py:72-82](../../ai-service/src/ai_service/api/v1/summarise.py#L72-L82) | too many failures becomes an API error |
| [decisions.md:85](../../ai-service/decisions.md#L85) | item 60 |

**Decision:** ids of the caller's own documents; a document over 30,000 characters is a `413` before any model call; the database connection is released before the slow calls.

**Why:**
- Ids keep tenant isolation: another tenant's id is a 404.
- Silently cutting a long text would summarise a **different** document.
- A model call takes seconds; holding a connection that long drains the pool.

**Cost:** long documents cannot be summarised yet, and the request waits 5 to 10 s because there is no background job.

---

## Quick revision card

| Topic | One line |
|---|---|
| Router | rules → small classifier → specialised prompt; `unclear` → large model |
| Rules | free but literal; they can be confidently wrong |
| Parser | exact label or `CATEGORY:` line, else `unclear` |
| Result | 53.9% cheaper on 14 queries, same average rubric, slower |
| Map-reduce | summarise in parallel, combine once |
| `gather` | `return_exceptions=True`, then re-raise bugs |
| Limit | semaphore, measured with `peak_in_flight`; timeout per call |
| Failures | retry once, tolerate 2, tell the reader |
| Thinking tokens | billed as output; count `total - prompt`; give a larger cap |
| LangGraph | state, nodes, edges; worth it for pauses and loops; I kept plain code |
