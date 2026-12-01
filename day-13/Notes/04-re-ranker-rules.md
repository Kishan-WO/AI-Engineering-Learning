# Rules for a re-ranker, compared with embeddings

Goes with [`learning/4.re-rankers.md`](../learning/4.re-rankers.md). Read [`03-what-a-re-ranker-ranks.md`](03-what-a-re-ranker-ranks.md) first.

## 1. Embeddings compared with a re-ranker
| Rule | Embeddings | Re-ranker |
|---|---|---|
| How it reads text | question and chunks **separately** | question and each chunk **together** |
| When it runs | chunks beforehand; the question at search time | only at search time |
| What is saved in my database | a vector for each chunk | **nothing** |
| Models for documents and questions | their vectors must be **compatible**: I use the same model | one model scores both together |
| If I change the model | embed all the searchable chunks **again** | **no re-embedding**, but test quality and speed again |
| What it can reach | the whole stored collection | **only the candidates search already found** |
| Scores | similarity between vectors | good for ordering; **do not compare scores of different re-ranker models** |

In my app, Jina also gets a different **task** for each side: `retrieval.passage` for document chunks and `retrieval.query` for questions.

**The most important rule:** a re-ranker **cannot bring back a missing chunk**. If the right chunk is not among the candidates, it cannot put it in the results.

## 2. The rules in my app
- **Off by default:** `RERANKER=none`. The other choices are `cohere` and `bge`.
- **Candidates:** it normally finds 50 and returns the number asked for. `RERANK_CANDIDATES` accepts 1 to 100. If a request asks for more results than that, enough candidates are found for the request.
- **Time limit:** it waits at most **3 seconds** (`RERANK_TIMEOUT_SECONDS`). If re-ranking fails or takes too long, I get the **order of the search**.
- **Set-up errors:** choosing an option that is not set up gives a 503 error.
- **Which question it gets:** my question, not the cleaned-up search version. In `/ask`, a follow-up is first rewritten so that it makes sense on its own.
- **Privacy:** it gets only chunks found inside the signed-in user's organisation.
- **Score threshold:** in vector search, the threshold filters results **before** re-ranking. Hybrid search does not allow a threshold.

**Two different numbers**
| | What it is |
|---|---|
| **3 seconds** | how long the app waits before it gives up on re-ranking |
| **300 ms at p95** | my target for deciding whether re-ranking is fast enough to switch on |

## 3. Limits of the providers
What I found on **30 November 2026**. These can change, so I check them again before I rely on them.

### Cohere, trial key
| Rule | What I found |
|---|---|
| Requests | 10 re-ranking requests a minute |
| Per month | 1,000 calls. I have not confirmed whether other Cohere services share this number |
| One "search" (pricing page) | one question with up to 100 documents; a document over 500 tokens is split |
| Allowed use | not for production or commercial use |
| My data | inputs and outputs may be used for research and development after removing identifying details; send no personal information |

My app makes **one attempt**, with no automatic retry.

### BGE, on my PC
- **No request or token quota**, and the app sends no text to an outside re-ranking service.
- It still has a **length limit**: 512 tokens by default for each question and chunk together. A longer pair is cut.
- It scores **one question at a time**. In my speed test it used about 3 GB of RAM.
- It is very slow on my PC (13.7 s for 10 chunks of about 325 tokens).

### Jina
My app uses Jina for **embeddings**. I did **not** build a Jina re-ranker.

## What I need to remember
- Embeddings are **stored**, so changing the model means embedding again. A re-ranker stores **nothing**.
- A re-ranker only re-orders what search found.
- A failure of the re-ranker must not break search.
- Provider limits and data rules are a part of choosing a re-ranker.

## Quick check
- Why do I not need to embed again when I change the re-ranker?
- The right chunk is at position 80 and only 50 candidates are re-ranked. Can the re-ranker help?
- What is the difference between the 3 s limit and the 300 ms target?
- Why can I not compare a Cohere score with a BGE score?
