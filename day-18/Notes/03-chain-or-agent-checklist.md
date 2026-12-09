# Chain or agent? A checklist

Written on 9 Dec 2026, from what I measured in notes 01 and 02. It is a starting point, not a law: it rests on 10 tasks and 43 golden questions.

## What I asked
How do I decide whether a question needs an agent, or a fixed chain such as plain RAG?

## 1. The questions to ask
| # | Question | If yes | If no |
|---|---|---|---|
| 1 | Are the steps known before I start? | **chain** | go on |
| 2 | Does the answer need facts from **several pages or sources**? | agent can help | chain |
| 3 | Does the next search depend on what the last one found? | agent | chain |
| 4 | Can I afford about 2× to 4× the cost and about 2× the time? | go on | chain |
| 5 | Do I have hard limits (steps, time, cost) and a clear message when one stops the run? | go on | **do not ship an agent yet** |
| 6 | Can I see whether it searched, and what it found? | go on | add the record first |
| 7 | Did I measure it against plain RAG on my own questions? | trust the numbers | measure first |

## 2. What my numbers say
| | Chain (plain RAG) | Agent |
|---|---|---|
| steps | fixed, 1 | 0 to 6, varies |
| cost per question | 0.0005 USD | 0.0011 to 0.0021 USD |
| two-page tasks | 16 of 24 correct | **23 of 24** |
| one-page questions | as good | not better |
| can answer without looking | no | **yes: 23 of 43 golden answers had no search** |
| a bad day at the provider | one failed call | a failed run, or the 60-second limit (5 of 43 questions) |

## 3. Failure patterns of an agent that I saw
| Pattern | My example | What it needs |
|---|---|---|
| answers from memory | A05: 0 searches in 4 of 4 runs | a rule or a check that a question about documents must search |
| searches again for text it cannot see | A10: the answer was past the 800-character cut | results that show enough, or a way to read the rest |
| hits a limit on a slow day | 5 of 43 golden questions | a time limit that fits the provider, and a fallback |
| reworded repeats | A10: 6 different queries | a limit on steps as the net, not only on identical calls |

## 4. What to log for an agent
- the question, every tool call with its arguments (counted, not written, if they can be personal), the result sizes, the stop reason, the model calls, the cost and the time;
- whether it searched at all (`steps = 0` is a signal worth counting);
- cost per correct answer, not only per call.

## 5. Chain first
Start with a chain. Add an agent only for the questions where the chain fails and the checklist says yes, and measure that on questions that were not used to build it.

## Quick check
1. Which two checklist questions point to an agent?
2. Which question decides "do not ship yet"?
3. What does the agent do that a chain cannot, and what does it cost?
4. Which pattern in my results is the hardest for a judge to see?
