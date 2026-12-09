# The agent against plain RAG (task 3)

Measured on 9 Dec 2026, with `gemini-3.1-flash-lite` as the answer model and `gemini-3.5-flash-lite` as the judge.

## What I asked
Is my hand-written agent better than plain RAG, and is it worth its cost?

## 1. The two setups
| | Plain RAG | Agent |
|---|---|---|
| steps | one search (5 chunks, as `/ask`), one answer | the model decides: search, search again, or answer |
| model calls | 1 | 1 to 7 |
| limits | none needed | 6 steps, 60 s, 0.05 USD, 3 identical calls |
| tools | none | `search_docs`, `get_current_time`, `get_exchange_rate` |

Both use the same documents (the Day 11 Corpus tenant), the same Day 14 correctness judge, and the same price table.

## 2. Test A: 10 multi-step tasks I wrote first
I wrote the 10 tasks, with the expected answer, key points and the pages that must be found, **before** any run. I checked that every quote exists inside one chunk. Six tasks need facts from **two different pages**, three are one-page controls, and one is partly unanswerable. I did not change the tasks after the first run.

I ran all 10 tasks **4 times**, because one run is noisy.

| | Agent (4 runs) | Plain RAG (4 runs) |
|---|---|---|
| judge says correct | 9, 8, 8, 9 (mean **8.5** of 10) | 7, 7, 7, 7 |
| correct **and** reached every needed page | 8, 6, 7, 8 (mean 7.25) | 6, 6, 6, 6 |
| cost per task | 0.0021 USD | 0.0005 USD (**4.3×** less) |
| cost per correct answer | 0.0024 USD | 0.0007 USD |
| time per task | 8 to 19 s | about 6 s |
| input tokens per task (run 1) | 6,680 | 1,508 |

| Kind of task | Agent | Plain RAG |
|---|---|---|
| six two-page tasks (24 answers) | **23** | 16 |
| A01 and A04 (the ones plain RAG fails) | 7 of 8 | **0 of 8** |
| three one-page tasks (12 answers) | 7 | 8 |

Plain RAG gave the **same** answer quality in every run. Its failures are not luck: one search with 5 chunks missed one of the two pages.

### The two things that went wrong for the agent, every time
1. **A10: it looped.** The key sentences sit at characters 1,171 and 1,358 of a 1,591-character chunk. `search_docs` cuts each result at 800 characters, so the agent saw "[cut: 791 more characters]" and never the answer. It searched again with reworded queries until the step limit, 4 runs out of 4. Loop detection did not help, because the queries were never identical. A10 alone was 37% of the agent's total cost and gave 0 correct answers.
2. **A05: it never searched.** The agent answered HTTP Basic auth from its own memory, with 0 searches, in 4 runs out of 4. The judge passed it 3 times, because it checks the answer, not where it came from.

## 3. Test B: 43 golden dev questions
The golden **dev** questions that have an answer and no earlier conversation: 43 of the 65. The holdout was not used. The 6 unanswerable dev questions were left out, because the agent does not use the app's exact refusal sentence and "refused when it should" would be unfair to it. One run per question.

| | Agent | Plain RAG |
|---|---|---|
| correct | 34 of 43 | 32 of 43 |
| cost per question | 0.0011 USD | 0.0006 USD |
| time per question | 17.4 s | 9.9 s |
| `lookup` (25) | 19 | 19 |
| `multi_chunk` (7) | **7** | 5 |
| `exact_id` (6) | 5 | 6 |
| `table` (5) | 3 | 2 |

The agent is only **2 questions ahead**, and the table below shows that this lead is not what it seems.

| What the agent did | Questions | Correct |
|---|---|---|
| answered **without any search** | 23 of 43 | 20 |
| searched | 20 | 14 (plain RAG got 16 on the same 20) |

- **6 of the agent's 8 "wins" over plain RAG had no search.** FastAPI and Pydantic are public documentation, so the model often knows the answer. Only 2 wins came from searching.
- **Plain RAG's 6 wins:** 5 are the agent stopped by its own limits (4 by the 60-second time limit, 1 by the step limit). The provider was slow that day, and plain RAG itself had one answer of 87 seconds.
- On these questions the golden set cannot tell "found it in the documents" from "knew it already".

## 4. What I conclude
| Question | My answer |
|---|---|
| Is the agent better? | **Only when a task needs several pages.** On those it was right 23 of 24 times, against 16 of 24. On ordinary one-page questions it was not better |
| Is it worth the cost? | on ordinary questions no: about 2× the cost and time for no clear gain. On two-page tasks one extra correct answer cost about 0.0035 USD |
| What must I fix before trusting it? | it does not search when it thinks it knows; it cannot read past 800 characters; and loop detection misses reworded queries |

## 5. Limits of this test
- Test A is 10 tasks that I wrote and then looked at. Test B is one run of 43 questions.
- The correctness judge cannot see whether the answer came from the documents. I did not run the faithfulness judge on the agent.
- The golden questions are about public documents, so a model can answer some without searching.
- The provider was slow on the golden run, and 5 of the agent's failures were the 60-second limit, not wrong answers.
- Cost counts only the answer model. The judge is not included. A model call that was cancelled by the time limit is not counted, so the agent's cost can be too low.
- The router idea ("plain RAG first, agent only if the answer looks weak") is **not** a Day 18 task. I did not build it. A small test on my own results looked good, but I chose its signal after seeing the failures, so it proves nothing.

## Quick check
1. Which kind of task did the agent win, and by how much?
2. Why does the judge pass an answer the agent gave without searching?
3. Why did loop detection not stop A10?
4. Why is the golden set weak for testing whether the agent used the documents?
