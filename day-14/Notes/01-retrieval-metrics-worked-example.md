# Retrieval metrics, calculated by hand

Goes with `learning/2.retrieval-metrics.md`. The numbers here can become the unit tests of task 2. I checked them with a few lines of Python.

`1` = the result brings a needed span that no higher result brought. `0` = it does not.

## 1. Three questions, k = 5
| Question | Needed spans | Rank 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| Q1 | 3 | 1 | 0 | 1 | 0 | 0 |
| Q2 | 1 | 0 | 0 | 1 | 0 | 0 |
| Q3 | 1 | 0 | 0 | 0 | 0 | 0 |

## 2. Question 1
```
hit@5       = 1                      at least one relevant result
recall@5    = 2 / 3  = 0.6667        2 of the 3 needed spans
precision@5 = 2 / 5  = 0.4           2 of the 5 results are useful
RR          = 1 / 1  = 1.0           the first relevant result is at rank 1

DCG@5  = 1/log2(2) + 1/log2(4)                 = 1 + 0.5            = 1.5
IDCG@5 = 1/log2(2) + 1/log2(3) + 1/log2(4)     = 1 + 0.6309 + 0.5   = 2.1309
nDCG@5 = 1.5 / 2.1309                                               = 0.7039
```
IDCG has three terms because three spans are needed: the best list has them at ranks 1, 2 and 3.

## 3. Question 2
```
hit@5 = 1      recall@5 = 1/1 = 1.0      precision@5 = 1/5 = 0.2      RR = 1/3 = 0.3333

DCG@5  = 1/log2(4) = 0.5
IDCG@5 = 1/log2(2) = 1.0
nDCG@5 = 0.5
```
Everything needed arrived (recall 1), but at rank 3, which RR and nDCG show.

## 4. Question 3
Nothing relevant: hit, recall, precision, RR and nDCG are all **0**. (IDCG is 1, so nDCG is 0, not undefined: there **was** something to find.)

## 5. The averages
| Metric | Q1 | Q2 | Q3 | Mean |
|---|---|---|---|---|
| hit rate@5 | 1 | 1 | 0 | **0.6667** |
| recall@5 | 0.6667 | 1 | 0 | **0.5556** |
| precision@5 | 0.4 | 0.2 | 0 | **0.2** |
| MRR | 1 | 0.3333 | 0 | **0.4444** |
| nDCG@5 | 0.7039 | 0.5 | 0 | **0.4013** |

The hit rate (0.67) and the recall (0.56) differ only because of Q1, which needs three spans.

## 6. The same Q1 at k = 1
```
hit@1 = 1      recall@1 = 1/3 = 0.3333      precision@1 = 1/1 = 1.0
DCG@1 = 1      IDCG@1 = 1 (min(3, 1) = 1 term)      nDCG@1 = 1.0
```
At k = 1 the list is as good as any list of one result can be (nDCG 1), although two thirds of the answer are missing (recall 0.33). One metric is never enough.

## 7. The double-count case
A question needs **one** span. Two overlapping chunks, at ranks 1 and 2, both hold it.

| | Gains | nDCG@5 | precision@5 |
|---|---|---|---|
| **wrong:** both count | 1, 1 | (1 + 0.6309) / 1 = **1.6309** (impossible) | 0.4 |
| **right:** the span counts once | 1, 0 | 1 / 1 = **1.0** | 0.2 |

## 8. Unit tests to write
1. The three questions above, each metric, with `pytest.approx`, and the means.
2. Q1 at k = 1.
3. The double-count case.
4. A question that needs more spans than k (IDCG uses k terms).
5. An empty result list: all zeros, no division by zero.
6. A question with no needed spans (unanswerable): refused by the function, not scored as 0.
7. The same sentence from the wrong document: not a match.
8. A span with a different line break from the chunk: still a match.
