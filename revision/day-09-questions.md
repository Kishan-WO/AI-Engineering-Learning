# Revision, Day 9: embeddings and a NumPy semantic search

15 questions: 8 technical (T) and 7 decision-based (D).

## How I answer

| Type | Shape of the answer |
|---|---|
| Technical | 1. the direct answer in one sentence → 2. tiny example → 3. the mistake it prevents |
| Decision | 1. what I chose → 2. why (with the number) → 3. what it costs → 4. when I would choose differently |

**Looking up the code:** open the file from the table and press `Ctrl+G` to jump to the line. Day 9 code is in this learning repo, under `day-9/scripts/`.

**For test practice:** cover the answer, say mine out loud, then mark it ✅ got it, 🟡 half, ❌ missed.

---

## Technical questions

### T1. What is an embedding, and why do queries and documents get a different task?

**Look here:**

| File and lines | What to look at |
|---|---|
| [embed_jina.py:38-40](../day-9/scripts/embed_jina.py#L38-L40) | model, document task, 1,024 dimensions |
| [search.py:38-58](../day-9/scripts/search.py#L38-L58) | the query side: `retrieval.query` |
| [2.what-an-embedding-is.md:5-59](../day-9/learning/2.what-an-embedding-is.md#L5-L59) | text to vector, queries against documents |
| [01-rag-architecture-and-embeddings.md:86-109](../day-9/Notes/01-rag-architecture-and-embeddings.md#L86-L109) | the same-model rule |

**Answer:** an embedding turns a text into a fixed list of numbers so that texts with similar meaning are close together. A short question and a long passage are different kinds of text, so some models are told which one they are reading.

| Side | Jina task |
|---|---|
| Stored sections | `retrieval.passage` |
| The user's question | `retrieval.query` |

**Rule to say:** vectors from different models cannot be compared. If I change the model, I re-embed the whole corpus.

**Also:** the vectors never go to the chat model. They only choose which **text** goes there.

### T2. Why is a dot product enough for cosine similarity?

**Look here:**

| File and lines | What to look at |
|---|---|
| [search.py:92-132](../day-9/scripts/search.py#L92-L132) | the whole search |
| [search.py:152-154](../day-9/scripts/search.py#L152-L154) | rows are normalised on load |
| [3.similarity-metrics.md:26-59](../day-9/learning/3.similarity-metrics.md#L26-L59) | cosine and dot product |

**Answer:** cosine is the dot product divided by both lengths. If every vector has length 1, the division is by 1.

```python
vectors = vectors / np.linalg.norm(vectors, axis=1, keepdims=True)
scores = vectors @ query_vec          # (N, D) @ (D,) -> (N,)
```

**The mistake it prevents:** a dot product on unnormalised vectors mixes length with direction, so a long vector can win without being closer.

### T3. Why `argpartition` and then `argsort`?

**Look here:**

| File and lines | What to look at |
|---|---|
| [search.py:109-119](../day-9/scripts/search.py#L109-L119) | the three steps and the edge case |
| [09-topk-argsort-vs-argpartition.md:1-30](../day-9/Notes/09-topk-argsort-vs-argpartition.md#L1-L30) | a worked example |

**Answer:** `argsort` orders all N scores, `O(N log N)`. `argpartition` only separates the k best, `O(N)`, in no particular order; then I sort just those k.

```python
top = np.argpartition(-scores, k)[:k]      # the k best, unordered
top = top[np.argsort(-scores[top])]        # order only those
```

The minus sign makes "smallest first" mean "highest score first". `k >= N` is handled separately.

**Honest size:** with 2,097 vectors the search takes under 1 ms either way. It matters with millions.

### T4. You cut a 1,024-number vector to 512. What must you do?

**Look here:**

| File and lines | What to look at |
|---|---|
| [02-renormalising-after-truncation.md:24-47](../day-9/Notes/02-renormalising-after-truncation.md#L24-L47) | the ranking example and the fix |
| [6.dimensions.md:31-43](../day-9/learning/6.dimensions.md#L31-L43) | Matryoshka embeddings |

**Answer:** normalise again. The first 512 numbers of a unit vector have length below 1, so the dot product is no longer a cosine.

```python
small = full[:, :512]
small = small / np.linalg.norm(small, axis=1, keepdims=True)
```

**Careful:** truncating works well only on models trained for it (Matryoshka). The query must be cut and normalised the same way.

### T5. How did you split the documents before embedding?

**Look here:**

| File and lines | What to look at |
|---|---|
| [load_corpus.py:40-45](../day-9/scripts/load_corpus.py#L40-L45) | the sizes |
| [load_corpus.py:116-145](../day-9/scripts/load_corpus.py#L116-L145) | cut at headings, not inside code fences |
| [load_corpus.py:148-165](../day-9/scripts/load_corpus.py#L148-L165) | join tiny sections |
| [load_corpus.py:168-192](../day-9/scripts/load_corpus.py#L168-L192) | cut very long ones |
| [embed_jina.py:57-59](../day-9/scripts/embed_jina.py#L57-L59) | the heading path is embedded with the text |

**Answer:** Markdown at headings of level 1 to 3 (if the page has over 300 words), PDFs at their bookmarks. Under 40 words joins a neighbour; over 1,500 words is cut into parts of about 1,000.

**Result:** 234 documents, 2,097 sections.

**Why:** one vector for a long text with many topics blurs all of them. The heading path gives a short section its context.

**Honest limit:** this is a stop-gap, not real chunking. The sizes were not measured against retrieval quality.

### T6. How do you embed 2,097 texts without breaking the rate limit or losing work?

**Look here:**

| File and lines | What to look at |
|---|---|
| [embed_jina.py:67-80](../day-9/scripts/embed_jina.py#L67-L80) | batches limited by count **and** tokens |
| [embed_jina.py:83-105](../day-9/scripts/embed_jina.py#L83-L105) | `Pacer`: the last 60 seconds |
| [embed_jina.py:108-136](../day-9/scripts/embed_jina.py#L108-L136) | retry 429 and 5xx, stop on other 4xx |
| [embed_jina.py:166-175](../day-9/scripts/embed_jina.py#L166-L175) | resume from saved batches |
| [embed_jina.py:196-202](../day-9/scripts/embed_jina.py#L196-L202) | check shape, `NaN` and length |

**Answer:** four ideas.
1. At most 32 texts and about 12,000 tokens per request.
2. A sliding one-minute window keeps me under 90,000 tokens and 90 requests.
3. Wait longer after each 429 or server error; a 400 is my mistake, so stop.
4. Save each batch at once, and reuse it only if the ids **and text hashes** match.

**Result:** 116 batches, 1,270,018 tokens, 235 s inside API calls out of 910 s; the rest was my own pacing.

### T7. What do recall@5 and MRR measure, and what exactly did you compute?

**Look here:**

| File and lines | What to look at |
|---|---|
| [benchmark.py:189-197](../day-9/scripts/benchmark.py#L189-L197) | `hit_at_k` and `reciprocal_rank` |
| [benchmark.py:200-209](../day-9/scripts/benchmark.py#L200-L209) | what counts as correct |
| [11-recall-at-k-and-mrr.md:28-72](../day-9/Notes/11-recall-at-k-and-mrr.md#L28-L72) | hit rate against share found, and MRR |

**Answer:** MRR is the average of 1 / rank of the first correct result. My "recall@5" is really a **hit rate**: did any section of a correct document appear in the top 5?

| | Jina | BGE-M3 |
|---|---|---|
| Hit rate @5 (what I reported) | 95% | 90% |
| Share of the correct documents found @5 | 85% | 82.5% |

The second row I recomputed from the saved results, because some queries have two correct documents.

**Point to say:** always name the definition next to the number.

**Also:** `benchmark.py` searches the top 10, so MRR counts a rank up to 10.

### T8. How do you find near-duplicates without building a huge matrix?

**Look here:**

| File and lines | What to look at |
|---|---|
| [detect_near_duplicates.py:26-72](../day-9/scripts/detect_near_duplicates.py#L26-L72) | the whole function |
| [detect_near_duplicates.py:47-52](../day-9/scripts/detect_near_duplicates.py#L47-L52) | the mask |
| [14-task-7-near-duplicates.md:9-11](../day-9/Notes/14-task-7-near-duplicates.md#L9-L11) | the bug |

**Answer:** compare blocks of 512 rows against all rows from the block's start, and keep only pairs where the second row comes after the first.

**The bug I fixed:** the first version reported 28 pairs; only 15 were different, because two rows in the same block met as A,B and as B,A.

**How I checked:** against the full `V @ V.T` upper triangle, at two thresholds and three block sizes: identical.

**Limit:** it is still `N × N` work. For millions of vectors I would ask a vector index for each row's neighbours.

---

## Decision-based questions

### D1. Why Jina for the corpus and not Gemini embeddings?

**Look here:**

| File and lines | What to look at |
|---|---|
| [05-task-2-embed-the-corpus.md:5-10](../day-9/Notes/05-task-2-embed-the-corpus.md#L5-L10) | the choice and the settings |
| [embed_jina.py:43-47](../day-9/scripts/embed_jina.py#L43-L47) | the budgets |

**Decision:** `jina-embeddings-v3`, 1,024 dimensions, with `truncate=false`.

**Why:** Gemini's free tier allows 1,000 texts a day per model; I had 2,097 sections, so three days. Jina's free key gives 10M tokens.

**Why `truncate=false`:** a text that is too long becomes an error, not a silently cut vector.

**Cost:** my text goes to another company, and the free tier is not a production plan.

**When differently:** private documents that may not leave my machine: a local model.

### D2. Jina or BGE-M3: which would you ship?

**Look here:**

| File and lines | What to look at |
|---|---|
| [12-task-5-jina-vs-bge-m3-benchmark.md:16-35](../day-9/Notes/12-task-5-jina-vs-bge-m3-benchmark.md#L16-L35) | the table and per-query ranks |
| [benchmark.py:103-114](../day-9/scripts/benchmark.py#L103-L114) | how BGE-M3 encodes queries |

| 20 queries | Jina v3 | BGE-M3 (CPU) |
|---|---|---|
| Hit rate @1 | 14/20 | 11/20 |
| Hit rate @5 | 19/20 | 18/20 |
| MRR | 0.81 | 0.71 |
| Hindi and Hinglish @5 | 5/5 | 5/5 |
| Embed the corpus | about 15 min | 3.5 hours |

**Decision:** Jina for this project: better at the top and far faster without a GPU.

**Cost:** dependence on an API, rate limits, text leaving the machine.

**When BGE-M3:** privacy, no per-token cost at high volume, or a GPU available.

**Detail:** the script asks BGE-M3 for a "query" prompt and falls back to plain encoding. The cached model config defines no prompts, so plain encoding is what applied. BGE-M3 normally needs no prefix.

### D3. Your first benchmark said BGE-M3 was better. Why did the result change?

**Look here:**

| File and lines | What to look at |
|---|---|
| [10-task-4-the-20-queries.md:39-47](../day-9/Notes/10-task-4-the-20-queries.md#L39-L47) | what was wrong with the labels |
| [benchmark.py:202-208](../day-9/scripts/benchmark.py#L202-L208) | exact ids, no fallback, stop on a bad label |
| [12-task-5-jina-vs-bge-m3-benchmark.md:43-45](../day-9/Notes/12-task-5-jina-vs-bge-m3-benchmark.md#L43-L45) | the wrong first run |

**Answer:** the scoring was broken. When a title did not match, **any** section of the whole source counted as correct, so 7 queries were almost impossible to miss. Some questions had no answer in the corpus at all.

**Decision:** exact document ids, no fallback, new answers checked by text search (not by asking the models), and an error if a label matches nothing.

**Cost:** I had already seen the first results when I rewrote some queries, so the set is not fully independent.

**Lesson:** check the labels and the scoring before believing a ranking.

### D4. Why a NumPy search and no vector database?

**Look here:**

| File and lines | What to look at |
|---|---|
| [search.py:141-156](../day-9/scripts/search.py#L141-L156) | load the whole matrix into memory |
| [08-task-3-numpy-search.md:46-54](../day-9/Notes/08-task-3-numpy-search.md#L46-L54) | timings and limits |
| [6.dimensions.md:5-25](../day-9/learning/6.dimensions.md#L5-L25) | memory and search time |

**Decision:** exact brute force.

**Why:** 2,097 vectors take 8.6 MB and under 1 ms. It is exact, so it is also the baseline for an approximate index later.

**Cost:** no filtering by tenant, no updates without rebuilding the files, everything in memory. One million vectors of 1,024 `float32` is about 4 GB.

**A gap I know:** the script does not check that `vectors.npy` and `meta.json` have the same number of rows. A mismatch would show wrong titles with no error.

**When differently:** many tenants, constant updates or millions of vectors: a vector database (Day 10).

### D5. Both models failed on "standard enthalpy of formation of liquid water". Why, and what would you change?

**Look here:**

| File and lines | What to look at |
|---|---|
| [13-task-6-queries-where-both-models-fail.md:10-21](../day-9/Notes/13-task-6-queries-where-both-models-fail.md#L10-L21) | what was returned and why |
| [load_corpus.py:219-223](../day-9/scripts/load_corpus.py#L219-L223) | raw PDF text |

**Answer:** the answer is one row of a table. That section has the formula `H2O(l)` and numbers, but not the words "enthalpy", "formation" or "water". The column names lost their symbols, and its heading is only "pages 1101-1102".

**What I would change:** keep table headers with the rows, use a parser that understands tables, and give each piece a meaningful title. Keyword search could help with formulas.

**Honest limit:** this is my explanation from reading the sections. I did not change them and re-run, so it is not proven.

### D6. Why a duplicate threshold of 0.97?

**Look here:**

| File and lines | What to look at |
|---|---|
| [14-task-7-near-duplicates.md:25-41](../day-9/Notes/14-task-7-near-duplicates.md#L25-L41) | counts per threshold, and what high cosine means |

| Threshold | Pairs |
|---|---|
| 0.99 | 2 |
| **0.97** | **15** |
| 0.95 | 28 |
| 0.90 | 155 |
| 0.85 | 689 |

**Decision:** 0.97, because 15 pairs are few enough to read.

**Honest part:** I did not tune it against pairs labelled right or wrong.

**Warning to say:** a high cosine often means "same layout", not "same text". The top pairs (0.997) are pages of one table that share about 10% of their text.

**So:** I would not delete automatically on the vector score. I would add a text overlap check or a person.

### D7. How much do you trust "95% against 90%"?

**Look here:**

| File and lines | What to look at |
|---|---|
| [12-task-5-jina-vs-bge-m3-benchmark.md:46-52](../day-9/Notes/12-task-5-jina-vs-bge-m3-benchmark.md#L46-L52) | the limits |
| [queries.json:1-30](../day-9/scripts/queries.json#L1-L30) | the labelled queries |

**Answer:** very little as a difference. It is **one query** out of 20.

- I wrote the queries and the labels myself.
- One run per model, one corpus.
- The Chemistry book is 57% of the words but only 3 of the 20 queries use it.
- Queries have between 3 and 152 correct sections, so some are much easier.

**What I can say:** both models handle my Hindi and Hinglish queries, and Jina ranked the right page first a bit more often. **What would settle it:** more queries, written by someone else, in the share of the real traffic.

---

## Quick revision card

| Topic | One line |
|---|---|
| Embedding | meaning as a fixed vector; same model for query and corpus |
| Cosine | normalise once, then a dot product |
| Top k | `argpartition`, then sort only k |
| Truncation | normalise again |
| Splitting | headings and bookmarks, join tiny, cut huge |
| Batching | count and token limits, sliding window, retry, resume by hash |
| Metrics | mine is a hit rate; MRR is mean of 1 / rank |
| Models | Jina 95% and MRR 0.81; BGE-M3 90% and 0.71; one query apart at 5 |
| Failures | tables without words, label choice, a Hinglish verb |
| Duplicates | block-wise, upper triangle; high cosine is not proof |
