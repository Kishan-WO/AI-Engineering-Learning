# Day 14: RAG evaluation

**Build target (from the plan):** a golden dataset, a runner for retrieval and generation metrics, a calibrated LLM judge, and a comparison of four configurations.

These are the learning notes, written **before** the build. The build is in `ai-service`, branch `day-14`: read its `READING-ORDER.md`, then `notes/day-14/feature-development.md` (what exists) and `notes/day-14/testing-results.md` (the numbers and conclusions). Where a note below describes the project, the build's log is the newer one. The tables under "What earlier days give me" and "Points to settle" describe the state **before** the build.

## Layout
```
day-14/
  README.md      this index
  learning/      the concept notes
  Notes/         worked examples and the day's required note
```

## Learning notes (`learning/`)
They follow the plan's "Learn" sections, in order:
| Note | Plan section | What it covers |
|---|---|---|
| `1.golden-dataset.md` | Golden dataset | what one item holds, coverage, synthetic questions with human editing, versions and a held-out part, what I already have |
| `2.retrieval-metrics.md` | Retrieval metrics | hit rate, recall@k, precision@k, MRR, nDCG, matching on text spans, why retrieval is measured alone |
| `3.generation-metrics.md` | Generation metrics | faithfulness, relevance, correctness, context precision and recall, citations, refusals |
| `4.llm-as-judge.md` | LLM-as-judge | rubrics, reason before score, calibration and agreement, evaluation libraries, evals in CI |

## Notes (`Notes/`)
| Note | Goes with | What it covers |
|---|---|---|
| `01-retrieval-metrics-worked-example.md` | `learning/2` | every metric calculated by hand, ready to become unit tests |
| `02-judge-failure-modes.md` | `learning/4` | **the day's required note:** how a judge goes wrong, how to see it, what to do |

## Tasks (from the plan)
| Task | What |
|---|---|
| **1** | A golden dataset of **at least 60** questions (starting from Day 12's 10), each with the expected answer, source document, source chunk(s) and a category; **at least 8** unanswerable and **at least 8** exact-ID questions |
| **2** | recall@k, precision@k, MRR and nDCG in Python or NumPy, with unit tests on hand-calculated examples; match sources on **document + text span**, not on a chunk id |
| **3** | Faithfulness, answer correctness and refusal correctness with an LLM judge; hand-label 30 answers and calibrate until agreement is **at least 85%** |
| **4** | Four configurations: baseline / +hybrid / +re-ranker / +query rewriting; one table with retrieval metrics, generation metrics, cost per query and p95 latency |
| **5** | Record what stays in the pipeline in `decisions.md` |
| **6** | A 15-question smoke eval in CI, with a threshold that fails the build (a mocked or cheap model) |
| Notes | Judge failure modes |
| Done when | I can answer "did the re-ranker help?" with a number instead of an opinion |

## What earlier days give me
The state of `ai-service`, branch `day-13`, on 2026-12-01.

**Questions I already have**
| Set | How many | What each has | What is missing for the golden set |
|---|---|---|---|
| Day 12, task 4 (`ask_chunking_questions.json`) | 10 | question, expected answer, key points, category, source document, quotes | source chunk(s): I saved quotes, which is what the span matching of task 2 needs |
| Day 9 labelled queries (`search_queries.json`) | 20 | question, correct **documents** | expected answer, spans, category. 4 arXiv labels lack `.pdf` |
| Day 13, task 4 (`day13_exact_queries.json`) | 5 | exact term, expected answer, source document, quotes | a category field |
| Day 12, task 3 (`ask_unanswerable.json`) | 5 unanswerable + 2 answerable controls | question, why it has no answer | expected answer = the refusal |

- 10 + 20 + 5 + 5 = **40** to start from (the 2 controls not counted). So **at least 20 more** are needed for 60, after I check that none repeat each other.
- **Unanswerable:** 5 of the 8 needed. **Exact-ID:** 5 of the 8 needed (Day 12's set has none I labelled that way).
- The 20 Day 9 queries need the most work: they only name documents.

**Code and results**
- `find_chunks` (Day 13) is the one function that does retrieval for `/search` and `/ask`, with flags for hybrid, re-ranking and query transformation. A config is a set of settings, so the runner does not need its own retrieval.
- The three local evaluation scripts of Days 12 and 13 already save every result, so that a score can be traced to what was retrieved.
- `/ask` has a fixed refusal sentence and checks cited numbers (Day 12). Both can be checked **by code**, with no judge.
- **30 hand-scored answers** from Day 12 (`day12_chunking_eval.json`): 20 correct, 3 partial, 7 wrong, after two corrections. They are a useful start for calibration, with limits (`learning/4`, section 4).
- **Earlier results to re-check on a larger set:** on 5 exact-name questions hybrid was slightly better than vector search (Day 13, task 4); on 25 questions query rewriting and multi-query did not help (Day 13, task 3).
- **No CI exists yet** in `ai-service` (no `.github/workflows` on `day-13`), no `evals/` folder; `decisions.md` exists.

## Points to settle at the start of the build
- **Where the dataset lives:** the plan's layout has `evals/`. One file, one item per line (JSON Lines), in git.
- **What a "relevant" result is:** document + text span (task 2), and what to do when a span is cut across two chunks (`learning/2`, section 4).
- **Which corpus:** `Day 11 Corpus`. If it changes, the spans must still be found in the new text, and the runner should fail loudly if one is not.
- **k:** the app keeps 5 by default. I report @5 and @10.
- **The four configurations:** the plan lists them with a "+". I read that as **cumulative** (each adds to the one before). If I want to know what one stage does alone, that is an extra run. I write the choice down.
- **Query transformation in config 4:** rewriting only, as the plan says. Day 13 measured it on mostly clear questions, where it had little to repair, so the golden set needs messy, short and Hinglish questions.
- **The re-ranker:** Cohere and `bge` are built. On Day 13 the re-ranker did not meet my 300 ms budget (Cohere added about 726 ms; `bge` was far slower on my PC), so it stays off. Its **quality** on my questions was not measured. Cohere's trial allows 10 calls a minute and 1,000 a month, which limits how often I can re-run.
- **Which model judges:** preferably not the model that wrote the answers (`Notes/02`).
- **What CI can run** without my keys or my database (`learning/4`, section 6).

## What to be careful about
- A dataset written by the person who built the system tends to ask what the system can answer. I add questions in the words of someone who has not read the documents.
- Every number needs its **count**: "5 of 8", not only a percentage.
- Do not tune on the whole dataset and then report the score on the same questions (`learning/1`, section 5).
- A run sends real requests: estimate first, then ask.
