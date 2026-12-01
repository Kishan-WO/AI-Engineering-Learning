# What does a re-ranker rank?

Goes with [`learning/3.bi-encoders-vs-cross-encoders.md`](../learning/3.bi-encoders-vs-cross-encoders.md) and [`learning/4.re-rankers.md`](../learning/4.re-rankers.md).

## In one line
A re-ranker ranks the **chunks that search has already found**, by **how relevant each one is to the question**.

It does **not** rank:
- my whole database,
- whole documents,
- or generated answers.

## Example
**Question:** "Which fruit is yellow?"

| Order from search | Order after re-ranking |
|---|---|
| 1. A car has four wheels and an engine. | 1. **A ripe banana is a yellow fruit.** |
| 2. A ripe banana is a yellow fruit. | 2. the next most relevant text |
| 3. The sky looks blue on a clear day. | 3. the rest |

The "before" order here is **made up** to show the idea. In my real tests with these sentences, Cohere and BGE both put the banana sentence first.

## Where it sits in my app
1. **Search** finds the candidate chunks: normally 50 when a re-ranker is on.
2. The **re-ranker** reads the question together with each chunk's text and gives each pair a **relevance score**.
3. The chunks are ordered by that score.
4. The app keeps the number asked for (**5 by default**).
5. `/search` returns those chunks. `/ask` sends them to the language model as the sources of its answer.

## What it reads, and what its score means
- **It reads** only the question and the **text** of each chunk. My app does not send the document title or other details as separate fields.
- **A higher score** means the model thinks this chunk is **more relevant** to the question. It does **not** prove that the text is true or that it fully answers the question.

## What I need to remember
**Search chooses which chunks are considered. The re-ranker chooses their order, and so which ones make the final list.**
