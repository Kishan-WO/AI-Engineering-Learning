# Revision, Day 13: hybrid search, re-ranking and query transformation

15 questions: 8 technical (T) and 7 decision-based (D).

## How I answer

| Type | Shape of the answer |
|---|---|
| Technical | 1. the direct answer in one sentence → 2. tiny example → 3. the mistake it prevents |
| Decision | 1. what I chose → 2. why (with the number) → 3. what it costs → 4. when I would choose differently |

**Looking up the code:** open the file from the table and press `Ctrl+G` to jump to the line. Line numbers are as of 3 Dec 2026 on `main`. The links into `ai-service` work on my PC, not on GitHub. On Day 14 the default search mode was changed to hybrid.

**For test practice:** cover the answer, say mine out loud, then mark it ✅ got it, 🟡 half, ❌ missed.

---

## Technical questions

### T1. Why add keyword search when I already have vector search?

**Look here:**

| File and lines | What to look at |
|---|---|
| [1.keyword-search.md:5-27](../day-13/learning/1.keyword-search.md#L5-L27) | BM25 intuition, exact identifiers |
| [hybrid_search.py:60-82](../../ai-service/src/ai_service/services/hybrid_search.py#L60-L82) | both searches, then combine |

**Answer:** vector search matches **meaning**, so it can blur an exact code or name. Keyword search matches the **word itself**.

```text
"What does OAuth2PasswordRequestForm do?"
vector  : pages about OAuth2 and forms
keyword : the chunks that contain exactly that class name
```

**Detail:** the two run one after the other, because one database session cannot run two queries at once.

### T2. How does your PostgreSQL keyword search work?

**Look here:**

| File and lines | What to look at |
|---|---|
| [keyword_search.py:13-37](../../ai-service/src/ai_service/services/keyword_search.py#L13-L37) | the SQL |
| [dc9c9cd03744_full_text_index_on_chunks.py:21-30](../../ai-service/alembic/versions/dc9c9cd03744_full_text_index_on_chunks.py#L21-L30) | the GIN index on an expression |
| [test_keyword_search.py:91-98](../../ai-service/tests/test_keyword_search.py#L91-L98) | the expression must match |

**Answer:** each word of the question becomes a phrase, the phrases are joined with **OR**, chunks are matched with `@@` against `to_tsvector('english', ...)`, filtered by tenant and ranked with `ts_rank`. Dots are read as spaces, so `pydantic.deprecated` works.

**Two traps:**
- The query must use **exactly** the same expression as the index, or PostgreSQL ignores the index.
- Values go in as parameters; the tsquery is built by PostgreSQL's own function, so user text cannot inject syntax.

**Say it correctly:** `ts_rank` is **not** BM25.

### T3. What is Reciprocal Rank Fusion, and why not add the scores?

**Look here:**

| File and lines | What to look at |
|---|---|
| [fusion.py:17-35](../../ai-service/src/ai_service/services/fusion.py#L17-L35) | the whole function |
| [01-rrf-worked-example.md:9-47](../day-13/Notes/01-rrf-worked-example.md#L9-L47) | worked by hand |
| [hybrid_search.py:32-57](../../ai-service/src/ai_service/services/hybrid_search.py#L32-L57) | the score becomes the RRF score |

**Answer:** each chunk gets `1 / (60 + rank)` from every list that has it, and the sums are sorted. A cosine similarity and a `ts_rank` are on different scales, so only **positions** are used.

```text
in both lists at rank 50:   1/110 + 1/110 = 0.0182
in one list at rank 1:      1/61          = 0.0164
```

**Consequence I saw:** with these settings, a chunk found by both searches beats any chunk found by only one. In one run all 200 results were found by both.

**After fusion** the score only gives order, so a similarity threshold is refused in hybrid mode (422).

### T4. Bi-encoder and cross-encoder: what is the difference?

**Look here:**

| File and lines | What to look at |
|---|---|
| [3.bi-encoders-vs-cross-encoders.md:5-40](../day-13/learning/3.bi-encoders-vs-cross-encoders.md#L5-L40) | side by side |
| [retrieval.py:151-226](../../ai-service/src/ai_service/services/retrieval.py#L151-L226) | candidates first, then re-rank |

**Answer:**

| | Bi-encoder (embeddings) | Cross-encoder (re-ranker) |
|---|---|---|
| Reads | query and document separately | the two together |
| Stored ahead | document vectors | nothing |
| Speed | fast over millions | slow per pair |
| Used for | finding candidates | ordering a shortlist |

**In my app:** with a re-ranker, 50 candidates are found and it picks the best `limit`.

### T5. What happens if the re-ranker fails or is slow?

**Look here:**

| File and lines | What to look at |
|---|---|
| [rerank.py:39-49](../../ai-service/src/ai_service/services/rerank.py#L39-L49) | a bad answer is refused |
| [rerank.py:89-112](../../ai-service/src/ai_service/services/rerank.py#L89-L112) | timeout and fail open |
| [test_rerank.py:119-159](../../ai-service/tests/test_rerank.py#L119-L159) | failures and cancellation |

**Answer:** it **fails open**: the search order is kept and the failure is logged by error **type** only. The answer is validated (right count, no repeated or unknown positions). A cancelled request still cancels.

**Also:** the database session is committed before the re-ranker is called, so no connection is held while waiting.

### T6. How do query rewriting and multi-query work?

**Look here:**

| File and lines | What to look at |
|---|---|
| [search_plan.py:30-74](../../ai-service/src/ai_service/services/search_plan.py#L30-L74) | what gets searched |
| [query_transform.py:80-99](../../ai-service/src/ai_service/services/query_transform.py#L80-L99) | rewrite with checks |
| [query_transform.py:104-137](../../ai-service/src/ai_service/services/query_transform.py#L104-L137) | other wordings |
| [retrieval.py:58-67](../../ai-service/src/ai_service/services/retrieval.py#L58-L67) | merge the lists with RRF |

**Answer:** **rewrite** cleans the question (typos, abbreviations) for searching; **multi-query** also searches other wordings and merges the result lists with RRF. Both are off by default.

**Fallback:** any failure searches the question as asked. A follow-up already rewritten in `/ask` is not rewritten twice. The re-ranker is asked about the user's question, not the rewrite.

### T7. How do you stop a rewrite from changing the question?

**Look here:**

| File and lines | What to look at |
|---|---|
| [query_transform.py:31-43](../../ai-service/src/ai_service/services/query_transform.py#L31-L43) | `exact_terms` |
| [query_transform.py:90-97](../../ai-service/src/ai_service/services/query_transform.py#L90-L97) | the checks |
| [query_rewrite/v1.md:1-10](../../ai-service/src/ai_service/prompts/query_rewrite/v1.md#L1-L10) | the rules in the prompt |

**Answer:** the prompt says to keep names and codes, and **code checks it**: words with a digit, `_`, `.`, `-` or an inner capital must still be there, else the original is searched.

```text
"why ERR_4021 on login"  ->  rewrite without ERR_4021  ->  rejected
```

**Principle:** ask in the prompt, **enforce in code**.

### T8. How do you know which search found the top result?

**Look here:**

| File and lines | What to look at |
|---|---|
| [retrieval.py:35-55](../../ai-service/src/ai_service/services/retrieval.py#L35-L55) | `FoundBy` |
| [retrieval.py:70-103](../../ai-service/src/ai_service/services/retrieval.py#L70-L103) | the log line |

**Answer:** each search records the rank of every chunk, and one line logs for the final top chunk: found by vector, keyword or both, both ranks, and its rank before re-ranking.

**Privacy:** ids and positions only, never the question or chunk text.

**What it does not say:** whether that chunk is right.

---

## Decision-based questions

### D1. Is hybrid better than vector search? What did you decide?

**Look here:**

| File and lines | What to look at |
|---|---|
| [testing-results.md:83-97](../../ai-service/notes/day-13/testing-results.md#L83-L97) | 5 exact-name questions |
| [testing-results.md:98-126](../../ai-service/notes/day-13/testing-results.md#L98-L126) | 25 questions |

**Answer:** slightly better on exact names, not shown in general.

| | Vector | Hybrid |
|---|---|---|
| 5 exact-name questions | | better on 2, same on 3 |
| 25 questions, MRR | 0.727 | 0.792 |
| 25 questions, right in first 5 | 22 | 21 |

**Day 13 decision:** build it, keep `vector` as default. **Day 14** changed the default to hybrid after better measurements (nDCG@5 0.486 to 0.578).

**Lesson:** one metric up and another down means "not shown".

### D2. How did you choose to match words (any or all)?

**Look here:**

| File and lines | What to look at |
|---|---|
| [testing-results.md:72-82](../../ai-service/notes/day-13/testing-results.md#L72-L82) | three ways compared |
| [README.md:56-141](../../ai-service/notes/day-13/README.md#L56-L141) | how it was tried |

| Way (20 questions) | hit@5 | MRR |
|---|---|---|
| all words must match | 4 | 0.215 |
| any word | 14 | 0.613 |
| **any word, dots as spaces** | **15** | **0.623** |

**Decision:** any word, dots as spaces.

**Why:** a natural question contains words that no single chunk has all of.

**Honest part:** I chose it **after** seeing these results, and some questions moved down.

### D3. Why is the re-ranker off?

**Look here:**

| File and lines | What to look at |
|---|---|
| [testing-results.md:154-182](../../ai-service/notes/day-13/testing-results.md#L154-L182) | times and the budget |
| [config.py:101-108](../../ai-service/src/ai_service/core/config.py#L101-L108) | `RERANKER=none`, 50 candidates, 3 s limit |

**Decision (Day 13):** off.

**Why:** the budget, set **before** timing, was at most 300 ms added at p95. Cohere added 700.9 + 25.1 = **726 ms**; 0 of 25 requests were within it.

**What I did not do:** raise the budget after seeing the result.

**Later:** Day 14 measured a real quality gain (correct answers 31 to 36 of 39) and kept it off anyway because of latency and the trial key.

### D4. Hosted re-ranker or a local open model?

**Look here:**

| File and lines | What to look at |
|---|---|
| [README.md:349-377](../../ai-service/notes/day-13/README.md#L349-L377) | what each needs |
| [testing-results.md:127-153](../../ai-service/notes/day-13/testing-results.md#L127-L153) | Cohere once, BGE speed |
| [bge_rerank.py:76-111](../../ai-service/src/ai_service/services/bge_rerank.py#L76-L111) | how BGE runs in the app |

**Decision:** Cohere first; `bge` stays an option behind the same interface.

| | Cohere | BGE on my CPU |
|---|---|---|
| 50 passages | about 0.56 s median | 66.8 s |
| Memory | none of mine | up to 3.2 GB |
| Data | leaves my machine | stays |

**When BGE:** a GPU, or data that may not leave.

**Limit:** neither one's **ordering quality** was measured on Day 13.

### D5. Why are query rewriting and multi-query off?

**Look here:**

| File and lines | What to look at |
|---|---|
| [testing-results.md:98-126](../../ai-service/notes/day-13/testing-results.md#L98-L126) | 25 questions |
| [README.md:743-780](../../ai-service/notes/day-13/README.md#L743-L780) | the rule set before the run |

**Decision:** off.

**Why:** no setting moved more questions up than down; multi-query in hybrid dropped the first 5 from 21 to 19. Rewrite added 1.2 s at the median, multi-query 3.4 s, and 14 model calls ran past the 5 s limit.

**Cost of the choice:** messy or very short questions might benefit, and I did not test them.

**Reopen when:** I have a set of badly typed, short, Hinglish questions and a faster model.

### D6. Which stage is slowest, and what would you optimise?

**Look here:**

| File and lines | What to look at |
|---|---|
| [testing-results.md:154-171](../../ai-service/notes/day-13/testing-results.md#L154-L171) | stage by stage |
| [02-two-stage-retrieval-and-latency-budget.md:34-82](../day-13/Notes/02-two-stage-retrieval-and-latency-budget.md#L34-L82) | where time goes, honest p95 |

| Stage | median | p95 |
|---|---|---|
| embed the question (Jina) | 548 ms | 787 ms |
| Cohere re-rank of 50 | 557 ms | 701 ms |
| **keyword search** | **232 ms** | **566 ms** |
| vector search, 50 | 58 ms | 76 ms |
| RRF merge | 0.5 ms | 0.7 ms |

**Answer:** among my own stages, the keyword search stands out. **I have not looked into why.** I would start with `EXPLAIN ANALYZE`: how many rows the OR query matches before `ts_rank` sorts them all.

**Careful:** with 25 requests, p95 is nearly the second slowest one.

### D7. 205 new tests passed. What do they not tell you?

**Look here:**

| File and lines | What to look at |
|---|---|
| [testing-results.md:27-57](../../ai-service/notes/day-13/testing-results.md#L27-L57) | tests, and bugs added on purpose |
| [testing-results.md:187-193](../../ai-service/notes/day-13/testing-results.md#L187-L193) | what was not tested |

**Answer:** they check the **logic** with fake services, not the quality of search.

**What made me trust them more:** I added 51 bugs on purpose; two tests turned out too weak and were fixed.

**Not covered:** whether re-ranking orders better, answer quality with any new feature, real concurrency, and the keyword SQL itself (SQLite has no such search).

---

## Quick revision card

| Topic | One line |
|---|---|
| Keyword search | PostgreSQL full text, any word, GIN index on the same expression |
| RRF | `1 / (60 + rank)`, positions only |
| Hybrid | slightly better on exact names; default later changed on Day 14 |
| Re-ranker | cross-encoder on a shortlist; fails open |
| Latency budget | 300 ms; Cohere added 726 ms, so off |
| BGE | works, far too slow on my CPU |
| Query transforms | no gain, seconds of delay, off |
| Guard | names and codes must survive a rewrite |
| Logging | which search found the top chunk, ids only |
| Honesty | small sets, mostly one run |
