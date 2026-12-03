# Revision, Day 14: evaluating RAG, retrieval metrics and an LLM as judge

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

### T1. What is a golden dataset, and what does one item hold?

**Look here:**

| File and lines | What to look at |
|---|---|
| [report.py:44-70](../../ai-service/src/ai_service/evals/report.py#L44-L70) | one item and its rules |
| [decisions.md:93](../../ai-service/decisions.md#L93) | item 64 |
| [1.golden-dataset.md:5-48](../day-14/learning/1.golden-dataset.md#L5-L48) | fields and how many |

**Answer:** a fixed set of questions with the answers I expect, written by hand, so two versions of the system can be compared.

| Field | Why |
|---|---|
| question, category, language | to see where it fails |
| expected answer, key points | to judge correctness |
| sources: document plus quote | to score retrieval |
| split: dev or holdout | to avoid tuning on the test |

**Mine on Day 14:** 60 questions (51 answerable, 9 not), 45 dev and 15 held out. Day 15 added five more.

**Why quotes, not chunk ids:** a chunk id belongs to one way of cutting the text; a quote survives a new chunker.

### T2. Explain hit@k, recall@k, precision@k and MRR as you compute them.

**Look here:**

| File and lines | What to look at |
|---|---|
| [metrics.py:30-38](../../ai-service/src/ai_service/evals/metrics.py#L30-L38) | when a chunk covers a source |
| [metrics.py:41-53](../../ai-service/src/ai_service/evals/metrics.py#L41-L53) | only **new** sources count |
| [metrics.py:56-76](../../ai-service/src/ai_service/evals/metrics.py#L56-L76) | the four scores |
| [01-retrieval-metrics-worked-example.md:7-57](../day-14/Notes/01-retrieval-metrics-worked-example.md#L7-L57) | by hand |

| Metric | Question it answers |
|---|---|
| hit@k | did at least one needed source appear? |
| recall@k | what share of the needed sources appeared? |
| precision@k | what share of the k results was useful? |
| reciprocal rank | how high was the first useful one? MRR is its mean |

**The trap it prevents:** two chunks holding the same fact must not count twice.

### T3. What is nDCG, and what problem did you hit?

**Look here:**

| File and lines | What to look at |
|---|---|
| [metrics.py:79-98](../../ai-service/src/ai_service/evals/metrics.py#L79-L98) | the best list my chunks allow |
| [metrics.py:101-113](../../ai-service/src/ai_service/evals/metrics.py#L101-L113) | DCG and nDCG |
| [2.retrieval-metrics.md:27-58](../day-14/learning/2.retrieval-metrics.md#L27-L58) | the metrics |

**Answer:** DCG adds the useful results, each divided by `log2(rank + 1)`, so lower ranks count less. nDCG divides by the DCG of the best possible list, giving 0 to 1.

**The problem:** with overlapping chunks, a "greedy" ideal list was not the best one and gave **1.63**. I now search over the orders for the real best.

**Limit:** nDCG values from two different chunkings are not comparable.

### T4. Faithfulness and correctness: what is the difference?

**Look here:**

| File and lines | What to look at |
|---|---|
| [3.generation-metrics.md:20-51](../day-14/learning/3.generation-metrics.md#L20-L51) | the two, and citations |
| [judge.py:113-139](../../ai-service/src/ai_service/evals/judge.py#L113-L139) | correctness: expected answer and key points |
| [judge.py:142-180](../../ai-service/src/ai_service/evals/judge.py#L142-L180) | faithfulness: the sources that were sent |

| | Compared with | Fails when |
|---|---|---|
| Correctness | my expected answer | a key point is missing or a statement is false |
| Faithfulness | the retrieved sources | a statement is not supported by them |

**Example:** a true fact from the model's own memory is **correct** but **not faithful**.

**Why both:** correct and unfaithful means the system is lucky, not reliable.

### T5. How did you make the judge's output trustworthy in code?

**Look here:**

| File and lines | What to look at |
|---|---|
| [judge.py:40-58](../../ai-service/src/ai_service/evals/judge.py#L40-L58) | strict reply schemas, reason before verdict |
| [judge.py:86-110](../../ai-service/src/ai_service/evals/judge.py#L86-L110) | unfinished or unreadable is an error |
| [judge.py:161-171](../../ai-service/src/ai_service/evals/judge.py#L161-L171) | contradictions and quote checks |
| [judge_correctness/v1.md:1-13](../../ai-service/src/ai_service/prompts/judge_correctness/v1.md#L1-L13) | the rules |

**Answer:** a strict JSON schema; the reason comes before the verdict; a cut off, invalid or self-contradicting reply is `error`, **not** a fail; the quotes it gives are searched in the sources.

**Injection:** answer and sources are escaped inside tags, and the prompt says tag content is never an instruction.

**Refusals** are judged by code (the exact sentence), with no model call.

### T6. What is judge calibration, and what is kappa?

**Look here:**

| File and lines | What to look at |
|---|---|
| [testing-results.md:68-87](../../ai-service/notes/day-14/testing-results.md#L68-L87) | 30 answers against my labels |
| [4.llm-as-judge.md:35-74](../day-14/learning/4.llm-as-judge.md#L35-L74) | agreement and kappa |
| [decisions.md:95](../../ai-service/decisions.md#L95) | item 66, the frozen judge |

**Answer:** label a sample myself **before** seeing the judge, then measure how often we agree. Kappa is agreement after removing what chance would give.

| 30 answers | Agreement | Kappa |
|---|---|---|
| correctness (after one label fix) | 29/30 | 0.93 |
| faithfulness | 29/30 | 0.93 |

**Known weaknesses:** too lenient on one answer (a missing key point), too strict on one, and its supporting quotes are often not exact copies.

### T7. What is the held-out split for?

**Look here:**

| File and lines | What to look at |
|---|---|
| [README.md:400-425](../../ai-service/notes/day-14/README.md#L400-L425) | my rules for it |
| [decisions.md:101](../../ai-service/decisions.md#L101) | item 72, the one run |
| [1.golden-dataset.md:76-88](../day-14/learning/1.golden-dataset.md#L76-L88) | versions and size limits |

**Answer:** questions I never tune on. If I tuned search on all questions, the score would describe those questions, not the system. If I change something because of a held-out result, those questions are no longer held out.

**My one run (12 answerable):** recall@5 0.667 to 0.792, correct 9 to 11 of 12, one faithfulness case worse. It agrees in direction, and with 12 questions it proves nothing alone.

### T8. How does the smoke check in CI work?

**Look here:**

| File and lines | What to look at |
|---|---|
| [smoke-eval.yml:14-40](../../ai-service/.github/workflows/smoke-eval.yml#L14-L40) | a throw-away pgvector service |
| [ci_smoke_eval.py:106-112](../../ai-service/scripts/ci_smoke_eval.py#L106-L112) | refuses a database not named `_smoke` |
| [ci_smoke_eval.py:167-189](../../ai-service/scripts/ci_smoke_eval.py#L167-L189) | compare with the baseline |
| [testing-results.md:172-198](../../ai-service/notes/day-14/testing-results.md#L172-L198) | deliberate breaks |

**Answer:** 15 questions over a small corpus run through the real search on an empty PostgreSQL. It fails when a mean score is more than **one question** (1/15) below the saved baseline. No key and no outside call: the question vectors are saved.

**Proof it works:** reversed vector order, an empty keyword search and wrong source numbers each failed it.

**Limit:** it checks search and wiring, not answer quality; a drop of about one question passes.

---

## Decision-based questions

### D1. Why did you make hybrid search the default?

**Look here:**

| File and lines | What to look at |
|---|---|
| [decisions.md:96](../../ai-service/decisions.md#L96) | item 67 |
| [testing-results.md:88-137](../../ai-service/notes/day-14/testing-results.md#L88-L137) | the four setups |
| [config.py:96](../../ai-service/src/ai_service/core/config.py#L96) | `SEARCH_MODE` |

| 39 dev questions | Vector | Hybrid |
|---|---|---|
| nDCG@5 | 0.486 | 0.578 (14 better, 4 worse) |
| recall@5 | 0.628 | 0.699 |
| refusals of answerable questions | 7 | 2 |
| correct answers | 31 | 31 |
| median search time | 536 ms | 842 ms |

**Decision:** hybrid by default, vector available per request.

**Say it exactly:** the gain is in **ranking and fewer refusals**, not in correct answers (4 better, 4 worse).

### D2. The re-ranker gave your best score. Why is it off?

**Look here:**

| File and lines | What to look at |
|---|---|
| [decisions.md:97](../../ai-service/decisions.md#L97) | item 68 |
| [testing-results.md:138-156](../../ai-service/notes/day-14/testing-results.md#L138-L156) | answers per setup |

**Gain:** correct 31 to 36 of 39 (5 better, 0 worse), nDCG@5 0.578 to 0.680, the table questions' recall 0.45 to 0.93.

**Why off:** about +0.6 s at the median and +0.9 s at p95 against a 300 ms budget, and a trial key (not for production, 10 requests a minute).

**How sure of the gain:** sign test p about 0.06, just above 0.05.

**When on:** a faster or licensed re-ranker, or a per-request rule (for tables), measured on the same questions.

### D3. Why not query rewriting?

**Look here:**

| File and lines | What to look at |
|---|---|
| [decisions.md:98](../../ai-service/decisions.md#L98) | item 69 |
| [testing-results.md:126-132](../../ai-service/notes/day-14/testing-results.md#L126-L132) | scores and times |

**Answer:** two days of measurements showed no gain: correct 36 to 35 of 39, no question better. 5 of 39 rewrite calls took over the app's 5 s limit (up to 26 s), and the app would silently skip them.

**Fair statement:** my questions are mostly clear; messy, short ones were not tested.

### D4. You changed one of your own labels after seeing the judge. Is that cheating?

**Look here:**

| File and lines | What to look at |
|---|---|
| [decisions.md:95](../../ai-service/decisions.md#L95) | item 66, the change said openly |
| [testing-results.md:80-87](../../ai-service/notes/day-14/testing-results.md#L80-L87) | the three disagreements |

**Answer:** it needs care, so I say it openly. My label for C21 was `fail`, but my own **written** rule fails only for a missing key point or a false statement, and I had passed a similar answer (C01). I applied the rule to both and moved correctness from 28 to 29 of 30.

**What to admit:** the change **favoured** the judge, and it was made after seeing its verdict. Both numbers are recorded; the judge's verdicts were not touched.

**Better next time:** a second person labels, and rules are tested on examples before labelling.

### D5. How confident are you in numbers from 39 questions?

**Look here:**

| File and lines | What to look at |
|---|---|
| [testing-results.md:110-121](../../ai-service/notes/day-14/testing-results.md#L110-L121) | better, worse and sign test |
| [testing-results.md:133-137](../../ai-service/notes/day-14/testing-results.md#L133-L137) | what it lets me say |
| [report.py:170-187](../../ai-service/src/ai_service/evals/report.py#L170-L187) | compare and p95 |

**Answer:** moderately, and only for direction. One question is **2.6 points**.

| Change | Sign test p |
|---|---|
| hybrid, nDCG@5 | 0.03 |
| hybrid, recall@5 | 0.22 |
| re-ranker, recall@5 | 0.23 |

**Also:** I compared many measures, so one 0.03 is not a clean test; one run per setup; my own questions.

**What I report:** counts of better and worse, not only averages.

### D6. Where does your system still fail?

**Look here:**

| File and lines | What to look at |
|---|---|
| [decisions.md:99](../../ai-service/decisions.md#L99) | item 70 |
| [testing-results.md:122-123](../../ai-service/notes/day-14/testing-results.md#L122-L123) | questions with nothing found |

**Answer:** questions with no needed source in the first 5: baseline 13, hybrid 9, re-ranker 6. **L1, L16 and L8 are missed by all four setups.**

**Decision:** stop adding search settings and look at those chunks and the chunking.

**Point to make:** a wrong answer can be a search miss; the model cannot answer from text it never saw. The 7 refusals of the baseline were all search misses.

### D7. What rules did you set so the evaluation stays honest?

**Look here:**

| File and lines | What to look at |
|---|---|
| [decisions.md:100](../../ai-service/decisions.md#L100) | item 71 |
| [testing-results.md:165-171](../../ai-service/notes/day-14/testing-results.md#L165-L171) | which changed, and the limits |
| [testing-results.md:199-205](../../ai-service/notes/day-14/testing-results.md#L199-L205) | what was not tested |

**Answer:**
1. Tune on development questions only.
2. Show every number with its count.
3. A real failure becomes a new dev item with a hand-written answer and quote.
4. Compare setups only with the same questions, judge and sources.
5. Report time as median and p95 with the count, and say when free-tier stalls spoil it.

**Example of rule 5:** p95 answer times of 19 s to 68 s came from 6 stalled calls of 119, so I did not use them to compare setups.

---

## Quick revision card

| Topic | One line |
|---|---|
| Golden set | questions, expected answers, quotes, dev and holdout |
| Retrieval | hit, recall, precision, MRR, nDCG on new sources only |
| nDCG | ideal list from what my chunks allow |
| Generation | correctness against expected, faithfulness against sources |
| Judge | strict schema, error is not fail, calibrated at 29/30 |
| Decisions | hybrid on; re-ranker off (latency, trial); rewriting off |
| Uncertainty | one question = 2.6 points; report better and worse |
| Failures | L1, L16, L8 missed everywhere |
| CI | 15 questions, throw-away database, one-question tolerance |
| Honesty | say the label change and the stalls |
