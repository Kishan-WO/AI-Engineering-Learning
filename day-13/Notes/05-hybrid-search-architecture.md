# Hybrid search architecture: how the parts are related

Goes with `learning/1.keyword-search.md` and `learning/2.fusion.md`.

## 1. The idea
Two searches look at the same chunks in different ways, and their two lists are merged.

| Search | Looks for | Good at | Weak at |
|---|---|---|---|
| Keyword | the same **words** | names, codes, exact terms | other words with the same meaning |
| Semantic | the same **meaning** | questions in my own words, Hinglish | exact identifiers |

## 2. The architecture

```text
                     User search query
          "Find an Apple smartphone with a good camera"
                               |
              +----------------+----------------+
              |                                 |
        KEYWORD SEARCH                    SEMANTIC SEARCH
        PostgreSQL full text              Vector search (pgvector)
              |                                 |
        question -> tsquery               question -> embedding (Jina, 1,024 numbers)
              |                                 |
        GIN index                         HNSW index
        (finds matching chunks)           (finds near vectors)
              |                                 |
        ts_rank                           cosine similarity
        (orders them)                     (orders them)
              |                                 |
        ranked list A                     ranked list B
              +----------------+----------------+
                               |
                    RRF: Reciprocal Rank Fusion
                    1 / (60 + position), added up
                               |
                    optional re-ranker (off by default)
                               |
                          Final results
```

The phone query is only an illustration. My own data is documentation, books and papers.

Both searches filter on `tenant_id` **inside their own query**.

## 3. How the four keyword words are related: tsvector, GIN, ts_rank, BM25
This is the part that is easy to mix up. Each one answers a different question.

| Name | What it is | Question it answers | In my app |
|---|---|---|---|
| `tsvector` | the text turned into a list of word stems with positions | "what words are in this chunk?" | yes |
| GIN index | an index from each stem to the chunks that have it | "**which** chunks have these words?" | yes |
| `ts_rank` | a score for a matching chunk | "in what **order**?" | yes |
| BM25 | another, usually better, way to score | "in what order?" (instead of `ts_rank`) | **no** |

```text
chunk text  ->  tsvector  ->  GIN index  ->  matching chunks  ->  ts_rank  ->  ordered list
              (prepare)       (find)                              (order)
                                                                  BM25 would replace this box
```

**BM25 is not a step after GIN.** It is an alternative to `ts_rank`. PostgreSQL does not include it; I would need an extension (for example ParadeDB) or another search engine (for example Elasticsearch).

**What BM25 does better, in short:** a rare word counts for more than a common one, repeating a word helps less and less, and long texts are adjusted for. `ts_rank` does not use how rare a word is across all my chunks.

## 4. Two moments: saving and searching

```text
WHEN A DOCUMENT IS SAVED                    WHEN SOMEONE SEARCHES
chunk -> embedding -> chunks.embedding      question -> embedding -> HNSW
chunk -> GIN index updated by PostgreSQL    question -> tsquery   -> GIN
```

I did not add a `tsvector` column. The GIN index is built on an **expression**:

```sql
CREATE INDEX ix_chunks_text_fts ON chunks
USING gin (to_tsvector('english', replace(text, '.', ' ')));
```

The search must write **exactly the same expression**, or PostgreSQL does not use the index. On a test database the query with `replace()` could use it, and the query without could not.

Real plan for a search for `model_validate`:
```text
Bitmap Heap Scan on chunks
  ->  Bitmap Index Scan on ix_chunks_text_fts
        Index Cond: (to_tsvector('english'::regconfig, replace(text, '.', ' ')) @@ '''model'' <-> ''valid'''::tsquery)
```
`valid` is the stem of "validate". `<->` means the two parts must stand next to each other.

## 5. How the question is matched
- Each word of the question becomes a phrase, and the phrases are joined with **OR**. Requiring all words found a right document in the first 5 for only 4 of 20 questions; "any word" did for 14.
- A dot is read as a space. Without this, `BaseModel.model_validate` is kept as the term `basemodel.model` plus `valid`, and a search for the shorter name misses it. With dots as spaces, a right document was in the first 5 for 15 of 20.

I chose these after looking at the results of those 20 questions, so they are not an independent test.

## 6. RRF: why positions and not scores
A cosine similarity and a `ts_rank` value are on different scales. Adding them would mean nothing. RRF uses only the **position** in each list.

Made-up example:

| Chunk | Position in semantic list | Position in keyword list | RRF score | Final |
|---|---|---|---|---|
| A | 1 | 3 | 1/61 + 1/63 = 0.03227 | 1st |
| D | 3 | 2 | 1/63 + 1/62 = 0.03200 | 2nd |
| C | not found | 1 | 1/61 = 0.01639 | 3rd |
| B | 2 | not found | 1/62 = 0.01613 | 4th |

A chunk found by **both** searches goes above a chunk found by only one. With 50 candidates from each search this always happens (even 2/110 is more than 1/61).

The result's `score` is then the RRF score. It only gives the order, so a similarity threshold is refused in hybrid mode.

## 7. Where each part is in the code

| Part | File |
|---|---|
| keyword search (SQL) | [keyword_search.py](../../../ai-service/src/ai_service/services/keyword_search.py) |
| GIN index | [migration dc9c9cd03744](../../../ai-service/alembic/versions/dc9c9cd03744_full_text_index_on_chunks.py) |
| semantic search | [search_service.py](../../../ai-service/src/ai_service/services/search_service.py) |
| HNSW index | [migration dc013ced71fa](../../../ai-service/alembic/versions/dc013ced71fa_hnsw_index_on_chunks_embedding.py) |
| RRF | [fusion.py](../../../ai-service/src/ai_service/services/fusion.py) |
| running both and merging | [hybrid_search.py](../../../ai-service/src/ai_service/services/hybrid_search.py) |
| the whole retrieval, re-ranker included | [retrieval.py](../../../ai-service/src/ai_service/services/retrieval.py) |
| settings: `SEARCH_MODE`, `HYBRID_CANDIDATES` (50), `RERANKER` | [config.py](../../../ai-service/src/ai_service/core/config.py) |

The two searches run **one after the other**, because one database session cannot run two queries at the same time.

## 8. What I measured
39 development questions, one run (Day 14):

| | Semantic only | Hybrid |
|---|---|---|
| nDCG@5 | 0.486 | 0.578 |
| recall@5 | 0.628 | 0.699 |
| refusals of answerable questions | 7 | 2 |
| correct answers | 31 | 31 |
| median search time | 536 ms | 842 ms |

Hybrid is the default since Day 14. The gain is in ranking and in fewer refusals, **not** in more correct answers.

## 9. Limits
- `ts_rank`, not BM25.
- The text is processed with the `english` setting. Hindi words are not stemmed as Hindi.
- The keyword search was the slowest of my own stages on Day 13 (p95 about 566 ms for 50 results). I have not looked into why.
- Qdrant can be used for the semantic side, but ingestion saves to PostgreSQL only.

## Quick check
- Which of `tsvector`, GIN and `ts_rank` **finds** chunks, and which **orders** them?
- Where would BM25 go, and what would it replace?
- Why does RRF ignore the scores?
- Why must the search use the same expression as the index?
