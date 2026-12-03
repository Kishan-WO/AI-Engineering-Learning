# Revision, Day 10: vector databases, tenant-isolated search

15 questions: 8 technical (T) and 7 decision-based (D).

## How I answer

| Type | Shape of the answer |
|---|---|
| Technical | 1. the direct answer in one sentence → 2. tiny example → 3. the mistake it prevents |
| Decision | 1. what I chose → 2. why (with the number) → 3. what it costs → 4. when I would choose differently |

**Looking up the code:** open the file from the table and press `Ctrl+G` to jump to the line. Line numbers are as of 3 Dec 2026 on `main`. The links into `ai-service` work on my PC, not on GitHub. Later days added to the search route (hybrid search, re-ranker), so `POST /search` does more today than on Day 10.

**For test practice:** cover the answer, say mine out loud, then mark it ✅ got it, 🟡 half, ❌ missed.

---

## Technical questions

### T1. What is approximate nearest neighbour search, and what is HNSW?

**Look here:**

| File and lines | What to look at |
|---|---|
| [1.why-a-vector-database.md:5-24](../day-10/learning/1.why-a-vector-database.md#L5-L24) | brute force, ANN, when exact is fine |
| [3.indexes-hnsw-and-ivfflat.md:5-27](../day-10/learning/3.indexes-hnsw-and-ivfflat.md#L5-L27) | the graph and its three settings |
| [chunk.py:58-72](../../ai-service/src/ai_service/db/models/chunk.py#L58-L72) | my index |

**Answer:** exact search compares the query with every vector. ANN looks at only a part of them and may miss some. HNSW is a layered graph: the search jumps across long links first, then walks short links towards closer vectors.

| Setting | When | What it controls | Mine |
|---|---|---|---|
| `m` | build | links per point | 16 |
| `ef_construction` | build | care while building | 64 |
| `ef_search` | every search | size of the candidate list | 100 |

**The mistake it prevents:** thinking an index search is exact. It is a trade of recall for speed, so I must measure the recall.

### T2. How is the vector stored and indexed in pgvector?

**Look here:**

| File and lines | What to look at |
|---|---|
| [16797ee0540c_chunks_table_with_a_vector_column.py:30-49](../../ai-service/alembic/versions/16797ee0540c_chunks_table_with_a_vector_column.py#L30-L49) | the extension, then the table |
| [dc013ced71fa_hnsw_index_on_chunks_embedding.py:28-38](../../ai-service/alembic/versions/dc013ced71fa_hnsw_index_on_chunks_embedding.py#L28-L38) | the HNSW index |
| [chunk.py:42-48](../../ai-service/src/ai_service/db/models/chunk.py#L42-L48) | the column and the model name |

**Answer:**

```sql
CREATE EXTENSION IF NOT EXISTS vector;
embedding vector(1024)
CREATE INDEX ... USING hnsw (embedding vector_cosine_ops);
```

**Traps I checked:**
- A vector of 3 numbers is refused: `expected 1024 dimensions, not 3`.
- The index was built for cosine. A query with the L2 operator `<->` silently does not use it.
- `embedding_model` is stored in every row, because vectors of two models must never be searched together.

### T3. Walk me through the search query.

**Look here:**

| File and lines | What to look at |
|---|---|
| [search_service.py:44-79](../../ai-service/src/ai_service/services/search_service.py#L44-L79) | embed the question (`retrieval.query`) |
| [search_service.py:142-153](../../ai-service/src/ai_service/services/search_service.py#L142-L153) | distance, tenant filter, order, limit |
| [search_service.py:155-163](../../ai-service/src/ai_service/services/search_service.py#L155-L163) | settings for this transaction only |
| [search_service.py:180-182](../../ai-service/src/ai_service/services/search_service.py#L180-L182) | sort again |

**Answer:** embed the question, then `ORDER BY embedding <=> query LIMIT k` with `WHERE tenant_id = ...`. `<=>` is cosine **distance**, so `score = 1 - distance`.

**Two details:**
- `set_config(..., true)` keeps `ef_search` and `iterative_scan` inside the transaction, so a pooled connection does not carry them.
- `relaxed_order` can return rows slightly out of order, so I sort by score in Python.

### T4. What does `hnsw.ef_search` do, and what happens when it is too small?

**Look here:**

| File and lines | What to look at |
|---|---|
| [search_service.py:21-27](../../ai-service/src/ai_service/services/search_service.py#L21-L27) | the two settings with the reason |
| [README.md:467-509](../../ai-service/notes/day-10/README.md#L467-L509) | the sweep |

**Answer:** it is how many candidates the walk keeps. Too small loses near chunks, and it also limits how many rows a plain index scan can return.

| `ef_search` | Exact top-5 chunks found | Rows for `limit=50` |
|---|---|---|
| 5 | 93/100 | 5 |
| 10 | 100/100 | 10 |
| 40 (default) | 100/100 | 39 to 40 |
| 100 | 100/100 | 50 |

**The dangerous part:** at 5, one query got **all five** results wrong and the response still looked normal. No error.

**Correct detail:** those row counts were with the index forced. Over HTTP the planner used an exact scan for large limits.

### T5. How does loading the same corpus twice not create duplicates?

**Look here:**

| File and lines | What to look at |
|---|---|
| [upsert_corpus.py:45-55](../../ai-service/scripts/upsert_corpus.py#L45-L55) | stable ids with `uuid5` |
| [upsert_corpus.py:126-145](../../ai-service/scripts/upsert_corpus.py#L126-L145) | `ON CONFLICT ... DO UPDATE` |
| [chunk.py:59](../../ai-service/src/ai_service/db/models/chunk.py#L59) | the unique constraint |
| [4.indexing-and-upserts.md:5-33](../day-10/learning/4.indexing-and-upserts.md#L5-L33) | what to store with each vector |

**Answer:** an **upsert** with a stable id. The same document and chunk number always give the same id, and `(document_id, chunk_index)` is unique, so a second load updates the rows.

**Detail:** a document that now has **fewer** chunks needs its old extra chunks deleted too; an upsert alone does not remove them.

**Result:** 2,097 chunks in about 8.7 s, using the vectors saved on Day 9, so nothing was embedded again.

### T6. Why can a filtered HNSW search return too few results?

**Look here:**

| File and lines | What to look at |
|---|---|
| [5.metadata-filtering.md:5-31](../day-10/learning/5.metadata-filtering.md#L5-L31) | pre-filter against post-filter |
| [README.md:271-282](../../ai-service/notes/day-10/README.md#L271-L282) | the small tenant |
| [search_service.py:23-27](../../ai-service/src/ai_service/services/search_service.py#L23-L27) | the fix |

**Answer:** the index returns its nearest candidates first and the tenant filter is applied **after**. If none of the candidates belong to a small tenant, it gets nothing.

| Tenant with 3 chunks, next to 2,097 others | Results |
|---|---|
| planner free (used the tenant index, exact) | 3 |
| HNSW forced, `ef_search = 40` | **0** |
| HNSW forced, `iterative_scan = relaxed_order` | 3 |

**Limit:** iterative scan stops at `hnsw.max_scan_tuples` (20,000 by default). I did not test a very large table.

### T7. What is the `VectorStore` protocol for?

**Look here:**

| File and lines | What to look at |
|---|---|
| [vector_store.py:36-63](../../ai-service/src/ai_service/services/vector_store.py#L36-L63) | the interface and its promises |
| [vector_store.py:66-88](../../ai-service/src/ai_service/services/vector_store.py#L66-L88) | pgvector behind it |
| [qdrant_store.py:94-127](../../ai-service/src/ai_service/services/qdrant_store.py#L94-L127) | Qdrant behind it |
| [deps.py:93-97](../../ai-service/src/ai_service/api/deps.py#L93-L97) | the switch |

**Answer:** the rest of the app depends on three methods (`search`, `upsert`, `delete_document`), not on a database. `VECTOR_STORE` picks the implementation.

**What the interface promises:** `tenant_id` is required and filtered inside the store's query; highest score first; the score is cosine similarity.

**Where the two differ, and I wrote it down:** pgvector writes belong to the caller's transaction; Qdrant applies them at once and cannot roll back.

### T8. How do vectors disappear when a document is deleted?

**Look here:**

| File and lines | What to look at |
|---|---|
| [chunk.py:35-37](../../ai-service/src/ai_service/db/models/chunk.py#L35-L37) | `ON DELETE CASCADE` |
| [document_service.py:150-162](../../ai-service/src/ai_service/services/document_service.py#L150-L162) | check owner, store, then database |
| [qdrant_store.py:152-162](../../ai-service/src/ai_service/services/qdrant_store.py#L152-L162) | delete filtered by tenant **and** document |
| [README.md:560-630](../../ai-service/notes/day-10/README.md#L560-L630) | the proof on the real database |

**Answer:** in pgvector the vector is a column of the chunk row, so the foreign key removes it in the same transaction. For Qdrant the app must delete there itself.

**Proof:** 5 chunks before, 0 after, and searching with exactly the deleted vectors returned nothing. Another tenant's delete got a 404.

**Careful claim:** "deleted" means no search returns them. PostgreSQL keeps dead rows on disk until `VACUUM`.

---

## Decision-based questions

### D1. pgvector or Qdrant: what did you keep, and why?

**Look here:**

| File and lines | What to look at |
|---|---|
| [pgvector-vs-qdrant.md:5-28](../../ai-service/notes/day-10/pgvector-vs-qdrant.md#L5-L28) | results and speed |
| [pgvector-vs-qdrant.md:29-52](../../ai-service/notes/day-10/pgvector-vs-qdrant.md#L29-L52) | operations and the decision |

**Decision:** pgvector stays the default; Qdrant is available by setting.

| 2,097 chunks, 20 queries | pgvector | Qdrant |
|---|---|---|
| Exact top 5 returned | 100/100 | 99/100 |
| Top 5 median | about 4.7 ms | about 4.7 ms |
| Delete | one transaction | the app deletes in two places |
| Services | the database I already run | one more |

**Cost:** vector load sits on the same database as the app.

**When Qdrant:** far more vectors, or filtered search over many tenants that `iterative_scan` and indexes do not solve. I would measure first.

**Do not claim:** that one index is better. 99 against 100 on one graph each shows nothing.

### D2. Why `ef_search = 100` when 10 already found everything?

**Look here:**

| File and lines | What to look at |
|---|---|
| [README.md:497-509](../../ai-service/notes/day-10/README.md#L497-L509) | the choice and its limits |
| [README.md:510-559](../../ai-service/notes/day-10/README.md#L510-L559) | applying it |

**Decision:** 100.

**Why:** a margin above the lowest value that worked, the API allows `limit` up to 50, and it cost about 0.3 to 0.6 ms more than 40.

**Cost:** slightly slower searches, and the right value must be measured again as the corpus grows.

**Honest limit:** I tuned only the search setting, not `m` or `ef_construction`.

### D3. How did you check that HNSW loses nothing?

**Look here:**

| File and lines | What to look at |
|---|---|
| [README.md:333-401](../../ai-service/notes/day-10/README.md#L333-L401) | the exact baseline |
| [README.md:402-466](../../ai-service/notes/day-10/README.md#L402-L466) | HNSW against exact |

**Answer:** I compared with **exact** search on the same queries, chunk by chunk, not only by hit rate.

| | recall@5 | Same chunks as exact | Median |
|---|---|---|---|
| Exact | 19/20 | baseline | 16.76 ms |
| HNSW, `ef_search` 40 | 19/20 | 100/100, same order | 3.39 ms |

**Detail to mention:** I read PostgreSQL's index usage counters before and after, to prove which plan really ran. An `EXPLAIN` of another statement would not prove it.

**Limit:** the one tenant owned all chunks, so the filter removed nothing in this test.

### D4. How do you know one tenant can never see another's chunks?

**Look here:**

| File and lines | What to look at |
|---|---|
| [search_service.py:145-150](../../ai-service/src/ai_service/services/search_service.py#L145-L150) | the filter is in the SQL |
| [test_search.py:151-218](../../ai-service/tests/test_search.py#L151-L218) | the SQLite test |
| [test_vector_store.py:111-144](../../ai-service/tests/test_vector_store.py#L111-L144) | the contract, both stores |
| [6.multi-tenancy.md:15-44](../day-10/learning/6.multi-tenancy.md#L15-L44) | isolation inside the query, classic bugs |

**Decision:** the filter lives inside each query, and the tenant comes from the login token. A `tenant_id` sent in the request body is ignored.

**Why not filter in Python afterwards:** one forgotten line leaks data, and the limit would be applied before the filter.

**Hardest test I ran:** tenant 2 owned **exact copies** of 5 chunks. Each tenant got only its own rows, under exact, planner and forced HNSW plans.

**Honest limit:** that check is a script on the real database. It covers search and delete, not every route.

### D5. With Qdrant, why delete from the vector store first?

**Look here:**

| File and lines | What to look at |
|---|---|
| [document_service.py:155-162](../../ai-service/src/ai_service/services/document_service.py#L155-L162) | the order and the reason |
| [test_vector_store_switch.py:75-122](../../ai-service/tests/test_vector_store_switch.py#L75-L122) | order, failure, other tenant |
| [qdrant_store.py:42-49](../../ai-service/src/ai_service/services/qdrant_store.py#L42-L49) | a clean error |

**Decision:** check ownership, delete the vectors, then the database row.

**Why:** if Qdrant fails, nothing is deleted and the user can retry (503). The other order could leave the text of a deleted document searchable.

**Cost:** there is no shared transaction. If the database commit fails after Qdrant succeeded, the document exists but cannot be found by search until I copy again.

**When differently:** with many writes I would use an outbox table and a worker that retries until both agree.

### D6. Qdrant first measured 266 ms against about 5 ms. What happened?

**Look here:**

| File and lines | What to look at |
|---|---|
| [pgvector-vs-qdrant.md:18-27](../../ai-service/notes/day-10/pgvector-vs-qdrant.md#L18-L27) | the vector column cost |
| [pgvector-vs-qdrant.md:53-58](../../ai-service/notes/day-10/pgvector-vs-qdrant.md#L53-L58) | the `localhost` trap |

**Answer:** it was not Qdrant. `localhost` tried the IPv6 address `::1` first while Qdrant listened on `127.0.0.1` only, and the client did not reuse the connection. With `127.0.0.1` it was 5.9 ms.

**A second trap:** at 50 results pgvector looked 3 times slower (about 21 ms against 7). My query loads the 1,024-number vector with every row; without it the same SQL took 3.60 ms. **I have not changed that yet**, so it is a ready improvement.

**Lesson:** check that I measure the thing I think I measure.

### D7. Your tests run on SQLite. What do they not prove?

**Look here:**

| File and lines | What to look at |
|---|---|
| [search_service.py:115-138](../../ai-service/src/ai_service/services/search_service.py#L115-L138) | the SQLite path |
| [test_vector_store.py:1-7](../../ai-service/tests/test_vector_store.py#L1-L7) | the file says it openly |
| [README.md:552-558](../../ai-service/notes/day-10/README.md#L552-L558) | limits of the settings change |

**Answer:** they prove the **contract** (tenant filter, order, threshold, delete), not the pgvector SQL, the HNSW index or the two search settings. Qdrant runs there in memory mode, not as a server.

**Why I accepted it:** fast tests with no containers. The real database is checked by scripts (`eval_search`, `compare_hnsw`, `verify_isolation`).

**Cost:** those scripts run only when I run them. A broken query could pass `pytest`.

**Better:** a CI job with a real pgvector container. (Day 14 added a smoke check on a throw-away pgvector database; it measures search quality, not these cases.)

---

## Quick revision card

| Topic | One line |
|---|---|
| ANN | trade a little recall for speed, and measure it |
| HNSW | `m` and `ef_construction` at build, `ef_search` at search |
| pgvector | `vector(1024)`, `<=>` cosine distance, index operator must match |
| `ef_search` | too small loses results silently; I use 100 |
| Filtering | post-filtering can starve a small tenant; iterative scan |
| Upsert | stable id plus unique `(document_id, chunk_index)` |
| Isolation | filter inside the query, tenant from the token |
| Delete | cascade in pgvector; vectors first with Qdrant |
| Choice | pgvector default; Qdrant behind one interface |
| Tests | SQLite proves the contract, scripts prove the real database |
