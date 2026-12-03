# Day 15: Observability

**Build target (from the plan):** end-to-end tracing, plus a cost and latency dashboard.

The learning notes were written before the build. **The build was done on 2 and 3 December 2026** in `ai-service` (branch `day-15`): its log is `notes/day-15/README.md`, and the runbook's section 8 holds what the build and the first drill corrected. The plan's work blocks: learn 2.5 h, build 5 h (Langfuse instrumentation, dashboard, debug drill), notes 0.5 h (debugging runbook).

## Layout
```
day-15/
  README.md      this index
  learning/      the concept notes
  Notes/         a worked example and the day's required note
```

## Learning notes (`learning/`)
They follow the plan's three "Learn" blocks:
| Note | Plan block | What it covers |
|---|---|---|
| `1.tracing.md` | Tracing | traces and spans, what to attach, request id and trace id, streaming, OpenTelemetry, sessions and users, sampling and PII |
| `2.monitoring.md` | Monitoring | cost, latency (TTFT, p50/p95/p99), errors, refusals, drift, feedback; what I can already count |
| `3.tools-and-langfuse.md` | Tools | what Langfuse needs to run, the version trap, the tools I only know by name, turning bad traces into golden items |

## Notes (`Notes/`)
| Note | Goes with | What it covers |
|---|---|---|
| `01-one-request-as-a-trace.md` | `learning/1` | one `/ask` request drawn as spans, with my own measured times |
| `02-debugging-runbook.md` | `learning/1`, `3` | **the day's required note:** how to find the root cause of a bad answer from a request id |

## Tasks (from the plan)
| Task | What |
|---|---|
| **1** | Run Langfuse in Docker Compose; instrument **every stage** of `/ask`, `/chat` and `/extract` |
| **2** | Log every retrieval (query, rewritten query, chunk ids, scores) so that a bad answer can be debugged after the fact |
| **3** | A dashboard: cost per query, p95 latency per stage, error rate, refusal rate |
| **4** | A debug drill: pick a bad answer by trace id and find the root cause **using only traces** |
| **5** | Turn **5 real failure traces** into new golden-dataset items |
| Notes | The debugging runbook |

The plan states no "Done when" line for this day.

## What earlier days already give me
The state of `ai-service`, branch `day-14`, on 2 December 2026. I read these in the code, not from memory.

| What | Where | Detail |
|---|---|---|
| A request id on every request | `core/middlewares.py` | header `X-Request-ID`: a safe incoming value is kept, otherwise a new `uuid4`; it is sent back in the response |
| JSON logs with context fields | `core/logging.py` | `request_id`, `tenant_id`, `user_id`, `duration_ms`, path, method, status, and the fields of the next two rows |
| One row per language-model call | table `llm_calls` (`db/models/llm_call.py`) | `request_id`, `tenant_id`, `user_id`, `feature`, `prompt_name`, `prompt_version`, `backend`, `model`, `operation`, `status`, `error_type`, `stop_reason`, input / output / cache tokens, `cost_usd`, `latency_ms`. A retry, a fallback call or a repair attempt each gets its own row |
| `feature` names in the rows | the code | `ask`, `ask_rewrite`, `chat`, `extract`, `route`, `router`, `router_classify`, `router_answer_unclear`, `search`, `summarise`, `summarise_map`, `summarise_combine`, and `judge` (Day 14) |
| One log line for each search | `services/retrieval.py` (Day 13) | search mode, wordings searched, whether the re-ranker was applied, which search found the top chunk, the top chunk's id and ranks. **Ids and positions only, never the question or a chunk's text** |
| Search stages are separate functions | `ask.py` | rewrite of a follow-up, embedding, `find_chunks` (vector, keyword, merge, re-rank), prompt building, streaming, citation check |
| Costs from a price table | `LLM_PRICES` in `core/config.py` | a model with no price is stored with `cost = NULL`, never 0 |
| Stage timings of the search | `scripts/results/day13_stage_timing.json` | for example vector search of 5: median 41.8 ms, p95 58.3 ms; keyword search of 50: median 231.7 ms, p95 565.8 ms; re-ranking 50 chunks with Cohere: median 556.9 ms, p95 700.9 ms (25 requests) |
| A golden dataset and scoring code | `evals/golden.jsonl`, `src/ai_service/evals/` (Day 14) | so a bad trace can become a test item |

## What is missing for the tasks
- **No spans.** Nothing records the **tree** of one request or the time of each stage. Only the language-model calls have times (`llm_calls.latency_ms`); search stages have times in my Day 13 script, not in production.
- **No time to first token.** A search of the code found no first-token time; for a stream I saw only a start time (`perf_counter`) in the accounting code. I check what `latency_ms` means for a stream before I build a dashboard on it.
- **The retrieval log line has only the top chunk**, not the ten chunk ids and scores that task 2 asks for, and not the query text (by design).
- **No cost for embeddings or re-ranking.** `llm_calls` holds only language-model calls. Jina and Cohere calls have no cost row.
- **No user feedback.** A search of the code for "feedback" found nothing.
- **No dashboard** and no Langfuse.

## Points to settle at the start of the build
- **Memory.** My PC has 15.9 GB of RAM; Docker may use about 7.7 GB (`docker stats` showed a 7.692 GiB limit); with my services and other programs running, 1.7 GB was free when I checked. Langfuse's own page recommends **4 cores and 16 GiB** for a Docker Compose VM, and its scaling guide lists ClickHouse alone at 2 CPU and 8 GiB. Whether the stack fits on my PC is **not measured**: first start it alone and read `docker stats`.
- **Which SDK for which server.** See `learning/3`, section 3.
- **What goes into a trace.** Questions, answers and chunk text can hold personal data or private documents. Decide what is stored, what is hidden, and test the hiding (`learning/1`, section 7).
- **Trace id and request id.** Use one id for both, or store both (`learning/1`, section 3).
- **Where new golden items from traces go.** They are new items in `dev`. The held-out part of Day 14 is not changed (`learning/3`, section 5).
- **Where the dashboard lives.** Langfuse's own dashboards, or SQL over `llm_calls`, or both (`learning/2`, section 8).

## What to be careful about
- A trace that fails to send must **never** break a request, as with the re-ranker.
- Tracing text sends my users' words to one more place. Treat it as a data flow with rules, like the Cohere trial.
- A percentage is shown with its count, as on Day 14.
- Facts about Langfuse and OpenTelemetry change quickly. Each one in the notes says when I checked it and from what.
