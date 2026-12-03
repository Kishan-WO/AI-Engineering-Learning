# Debugging runbook: from a bad answer to its root cause

Goes with `learning/1` and `learning/3`. **This is the day's required note.** Sections 1 to 7 were written before the build; **section 8 corrects them after the build and the first drill** (3 December 2026). Where they differ, section 8 is right. It is written before the build, from what my app records now and what the build is meant to add. After the debug drill I correct it with what the traces could and could not tell me.

**The rule of the drill:** use only the trace. If the trace cannot answer a question below, write the question down: the trace is missing a field.

## 1. Get the ids
| What I have | Where to find the rest |
|---|---|
| a request id | it is in the `X-Request-ID` header of the response and in every log line of that request |
| a conversation id | the conversation and its messages; each message belongs to a request |
| the bad answer's text | search the stored messages; then take its request id |
| a user's report ("it was wrong yesterday around 3 pm") | `llm_calls` for that user and time; each row has the `request_id` |

## 2. Look at the trace in this order
The order follows the request, because **an early mistake shows up as a late symptom**.

| # | Question | Where to look | If the answer is "no" or odd |
|---|---|---|---|
| 1 | Did the request **fail** or finish normally? | status, error type, `stop_reason` | an error: infra or model (section 3, row G); `length`: the answer was cut off |
| 2 | Was it a **follow-up**, and was the question rewritten correctly? | the rewrite span: input and output | a rewrite that lost the meaning, or the app rejected it and used the short original |
| 3 | What was **searched**? | the search span: the text, the mode, the settings | the query is not what the user meant, or the wrong mode |
| 4 | Were the **needed chunks retrieved**? | the ten chunk ids and scores, and the needed text from my notes | **not among the ten**: a retrieval problem (row A) |
| 5 | If they were, **where** did they rank? | ranks before and after re-ranking, `reranked` | at rank 8 of 10 but the app uses 5: ranking (row B); a re-ranker that **failed open** (row C) |
| 6 | Did the model **get** the right sources in the prompt? | the prompt's source ids and the prompt version | the text was cut or the chunk is a bad split (row D) |
| 7 | Did the model **use** them? | the answer, the citations, `invalid_citations` | the text was there but the answer ignored or changed it (row E) |
| 8 | Was refusing or answering **right**? | the refusal sentence; the golden answerability | refused with the source in the prompt (row E); answered with no source (row F) |

## 3. Root-cause classes
| | Class | Evidence in the trace | First thing to try | Test to add |
|---|---|---|---|---|
| **A** | **Retrieval miss:** the needed text is not in the top 10 | chunk ids without the needed chunk; same at 50 | check the chunking and parsing of that document; hybrid search for exact names; query wording | a golden item; recall@10 of this question |
| **B** | **Ranking:** found, but too low | the chunk is at rank 6 to 50 | the re-ranker, the number of sources sent | the same item; nDCG and recall@5 |
| **C** | **A stage failed open:** the re-ranker or a rewrite was skipped | `reranked = false`, a warning, a rejected rewrite | the cause of the failure (timeout, key, limit) | a test that the stage runs, or an alert on its rate |
| **D** | **Chunking or parsing:** the text is split or lost (a table cut, code missing) | the chunk text in the prompt is incomplete | the chunker, the parser; the documents have no code samples for some pages (Day 9 corpus) | a parsing test on that page |
| **E** | **Generation:** the right text was sent, the answer is wrong, unfaithful or an unneeded refusal | sources contain the answer; the answer does not | the prompt version; the model; the number of sources | faithfulness and correctness checks of Day 14 |
| **F** | **Missing knowledge:** the corpus does not hold the answer, and the app answered anyway | no needed text anywhere in the corpus; no refusal | the refusal rules; add the document if it should be there | an unanswerable golden item |
| **G** | **Infrastructure:** a provider error, a timeout, a limit | error status, retry rows, fallback rows | retry and fallback settings; quotas | an alert on the error rate |
| **H** | **The question:** unclear, outside the use, or an attack | the question text and the user's goal | answer rules; guard rules | a golden item or a rule |

Why steps 4 to 6 come before step 7: on Day 12 my note on retrieval says that where an answer was "I don't know", the expected text was often **not among the sources**, and on Day 14 the refused table question (L13) was a search miss. That points to **A or D** more often than **E**. I have **not counted** the causes of all my bad answers, so this is a reason to look there first, not a measured share.

## 4. Decide and write it down
After the root cause, in the note of the incident:
1. **Request id and trace id.**
2. **The class (A to H)** and the evidence: the span and the value.
3. **The fix I will try**, and how I will know it worked (a metric of Day 14, not a feeling).
4. **A golden item** for it (`learning/3`, section 5), in `dev`, with the expected answer and source quote written by me.
5. **What the trace could not tell me.** This becomes a new field, a new log line or a new span.

## 5. What I can do today, and what the build must add
| Step | Possible today? | What the build adds |
|---|---|---|
| 1 ids | yes: header, logs, `llm_calls`, messages | one id for logs, rows and traces |
| 2 rewrite | partly: the answer's `search_query` | the rewrite's input, output and rejection |
| 3 what was searched | partly: mode and wordings in the log line | query text (redacted), settings |
| 4 chunks retrieved | **only the top chunk** in the log line | **ten chunk ids and scores** |
| 5 ranks | top chunk's rank before re-ranking | all ranks |
| 6 the prompt | no | prompt version and source ids |
| 7 the answer and citations | stored answer; `invalid_citations` in the `done` event | in the trace |
| 8 right to refuse | no | the golden item that matches |
| time of each stage | no | spans with times |

## 6. The drill (task 4): a form to fill in
| Field | |
|---|---|
| who picked the trace, and how | |
| trace id | |
| what the user saw | |
| classes I ruled out, and with which span | |
| the root cause (A to H) | |
| the evidence: span and value | |
| **questions the trace could not answer** | |
| the fix and how I will measure it | |
| the golden item id | |
| time from the trace id to the root cause | |

I fill this in for the first drill and correct this runbook from it: a runbook that was not tested is a guess.

## 7. Rules for myself
- Start at the **earliest** span that looks wrong, not at the answer.
- **Do not guess when a field is missing**: add the field.
- Look at **three** similar bad requests before I call a cause general. One trace can be bad luck.
- A fix is not done until its golden item **passes** and the other items **still pass**.
- Never copy a user's text into a note or a test without removing personal data.

## 8. After the build and the first drill

### How to open a trace
Langfuse on my PC: `http://localhost:3001`, then Tracing, or the link `.../project/<project id>/traces/<trace id>`. From a **request id** (the `X-Request-ID` header): the root step `POST /api/v1/ask` has it in its metadata. Reading by code: only `GET /api/public/v2/observations` works in server 4.91 (the old `/api/public/traces` gives 404).

### What a trace of `/ask` holds now
| Step | What to read there |
|---|---|
| `POST /api/v1/ask` | status code, duration, request id, tenant; the user id; level ERROR for a status of 500 or more |
| `embedding` | the text that was embedded, the model |
| `retrieval` | the query, the query that is re-ranked, the mode; **chunk ids, `chunk_index`, scores**; for the top chunk `found_by`, `vector_rank`, `keyword_rank`, `rank_before_rerank` |
| `rerank` | `reranker`, `reranked` (false with a re-ranker named means it failed open) |
| `llm stream` / `llm generate` | the messages sent (with the sources and their **titles**), the answer, tokens, cost, prompt version, first-token time; one step **for each attempt**, a failed one with level ERROR and the kind of error |
| score `refusal` | True when the answer is exactly the refusal sentence |

`/chat` and `/extract` have the root and the model steps only (I have not run them live yet).

### The order that worked
1. Result and time: status, retries, which step took the time.
2. **Was the refusal or the answer fair for what the model received?** Read the sources in the model step's input.
3. If the model did not get what it needed: which **documents** came back, and **which piece** of each (`chunk_index`, the first line of the source).
4. Only then: scores, which search found the top chunk, ranks.

### The first drill, filled in
| Field | |
|---|---|
| who picked the trace | it was given to me: a known miss among my real requests (L1) |
| trace id | `b9c141cd9c5a261c670155fdd0450c05` |
| what the user saw | "I don't know based on the provided documents." for "How do I define a path parameter in FastAPI?" |
| ruled out | G (no error, one model call, 2.59 s in all); C (`reranker: none`, nothing to fail); E (no source explains the syntax, so the refusal was fair) |
| root cause | **A, retrieval miss**, of a special kind: the right page, the wrong piece (chunk 17, "OpenAPI support") |
| evidence | `chunk_index` 17 on the first item of `retrieval`; the source "Path Parameters" in the model input does not explain how to declare one |
| what the trace could not answer | whether a better chunk **exists**: I confirmed outside the trace that the answer is in chunk 0 of that page; which documents came back, without opening the model input |
| fix to try | page title and section path in each chunk's embedded text, or add the page's opening chunk; measured by recall@5 on the development questions |
| golden item | L1 already exists; five similar failures became `F01` to `F05` |
| time from trace id to root cause | not measured |

**Who did what:** I read the trace and did the first two rounds (the answer, the five sources, scores and times, that the refusal was fair). The root-cause sentence and the fix were drafted for me. Next drill: I write the sentence first.

### Corrections to the sections above
- Section 5: ten chunk ids are not logged; the trace holds the chunks that are **returned** (5), not all candidates. The prompt **is** in the trace now.
- Section 2, step 4 ("is it among the ten?") cannot be answered from the trace alone: it needs a wider search or the corpus.
- **A missing field to add:** the title and `chunk_index` of each chunk on the `retrieval` step.
- **Check a dashboard against another source.** A chart with a breakdown on the boolean score view showed 5 or 2 scores when there were 9.
- A slow request is not the search until the steps say so: my two requests of about 64 s were a **60 s model timeout** followed by a retry.
