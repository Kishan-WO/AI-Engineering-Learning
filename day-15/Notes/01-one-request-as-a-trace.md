# One `/ask` request as a trace

Goes with [`learning/1.tracing.md`](../learning/1.tracing.md). The shape is how `api/v1/ask.py` works today. **The times are my own medians from Day 13** (stage timings on my PC and network); the model call is **not measured** here, so it has no number. This is an illustration of what a trace would show, not a recording of one.

## 1. A request in the default settings
Settings: vector search, no re-ranker, no query rewriting; a question without history.

```
trace  POST /ask                                   request_id = 7f3c...
 ├─ embed the question (Jina)                      median 547.9 ms
 ├─ find_chunks, vector search for 5               median  41.8 ms
 ├─ build the prompt (5 numbered sources)          not measured
 ├─ generation (streamed)                          not measured
 │     first token at ?, last token at ?
 ├─ citation check                                 not measured
 └─ save the two messages                          not measured
```
**What the known part already says:** before the model starts, the embedding and the search take about `547.9 + 41.8 = 589.7 ms` at the median, and **93%** of that (`547.9 / 589.7`) is the call to Jina, which is outside my PC. Making my own search faster would change little for the user; the embedding call dominates.

**A caution:** the sum of two medians is not the median of the sums. It is a rough guide. A trace of real requests gives the real distribution.

## 2. The same request with the Day 13 extras
Hybrid search, a re-ranker, and a rewrite of the question first:
```
trace  POST /ask
 ├─ rewrite of the question (model call)           not measured
 ├─ embed the question (Jina)                      median 547.9 ms
 ├─ find_chunks
 │    ├─ vector search for 50                      median  57.5 ms
 │    ├─ keyword search for 50                     median 231.7 ms
 │    ├─ merge (RRF)                               median   0.5 ms
 │    └─ re-rank 50 chunks (Cohere)                median 556.9 ms
 ├─ ... as above
```
Each extra stage is one more span, so a trace shows **what each setting costs in time for one request**. On Day 13 I judged it by a budget of 300 ms at p95 and the re-ranker alone had p95 700.9 ms.

## 3. What each span must carry
| Span | Input | Output | Other |
|---|---|---|---|
| rewrite | the question (redacted) | the rewritten question | model, tokens, cost, `prompt_name@version`, status, whether the app **rejected** the rewrite |
| embed | the text length, not the text | the vector size | model name, time, status |
| search | question text, mode, limit | **the chunk ids and scores** (10), not the chunk text | mode, `wordings_searched`, time |
| re-rank | the number of candidates | the new order of ids | whether it **was applied** (`reranked`), or failed open |
| generation | the prompt version, the **ids** of the sources, the question | the answer, `stop_reason` | model, tokens, cost, first-token time, status |
| citation check | the answer | cited numbers, **invalid numbers** | |

The point of the "search" row: with the chunk ids and scores in the trace I can see **which chunks the model got**. Most bad answers have their cause here (Day 12 and 14: the right text was not among the sources).

## 4. Where this request can end in different ways
The same tree ends differently, and the trace must show it:
| Ending | What the trace shows |
|---|---|
| normal answer | all spans closed, status ok |
| exact refusal | search spans, then a generation with the refusal sentence, or **no generation** when search found nothing |
| the model fails before the first token | an error status on the generation span, and the HTTP error |
| the client leaves in the middle | generation span closed with status `cancelled`, **not** error |
| the re-ranker fails | the re-rank span is **ok** for the request but marked "failed open"; the order is the search's |
| the model is cut off | `stop_reason = length`, status ok |

## 5. What I can find today without any new tool
For one request id, today:
1. the `X-Request-ID` response header;
2. the JSON log lines of that request (`request_id`): the HTTP line, one line per model call, one line for the search with the top chunk;
3. the `llm_calls` rows with that `request_id`;
4. the stored conversation messages.

**What I cannot find:** the ten chunk ids and their scores, the time of each non-model stage, the first-token time, and the rewritten question as stored text (only the answer's `search_query` in the `start` event). These are exactly the holes the build must close.
