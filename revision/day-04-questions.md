# Revision, Day 4: LLM fundamentals

15 questions with answers: **9 technical** (T) and **6 decision-based** (D). They come from my Day 4 code (`day-4/tasks/`), concept notes (`day-4/learning/`) and task notes (`day-4/Notes/`).

## How I answer
| Kind | Shape of a good answer |
|---|---|
| **Technical** | 1. the direct answer in one sentence → 2. a tiny example or number → 3. the mistake it prevents |
| **Decision** | 1. what I chose → 2. why → 3. what it costs → 4. when I would choose differently |

**Looking up the code:** each question has a table of files and line numbers. Click a link, or open the file, press `Ctrl+G` and type the line number. Line numbers are as of 3 December 2026.

**For test practice:** read only the question, answer aloud in under a minute, then compare. Mark each one: ✅ knew it, 🟡 partly, ❌ no.

**Careful with model facts:** model names, prices and limits here are what I saw on Day 4. They change. In an answer I say "when I measured it".

---

## Technical questions

### T1. How does a language model produce an answer?

**Look here in my notes:**

| File and lines | What to look at |
|---|---|
| [1.how-an-llm-works.md:5](../day-4/learning/1.how-an-llm-works.md#L5) | predict the next token |
| [1.how-an-llm-works.md:40](../day-4/learning/1.how-an-llm-works.md#L40) | the three training stages |
| [1.how-an-llm-works.md:51](../day-4/learning/1.how-an-llm-works.md#L51) | the transformer, in simple words |

**Answer:** It predicts **one token at a time**: it gives a probability to every token it knows, one is chosen, added to the text, and the loop repeats until it ends.
**Training in three words:** pretraining (knows a lot), instruction tuning (does what I ask), preference tuning (answers the way people prefer). **Attention** lets each token look at the others to decide which matter.
**Mistake it prevents:** thinking the model looks facts up. It produces what is **likely**, not what is **verified**.

### T2. What is a token, and how is the vocabulary built?

**Look here in my code and notes:**

| File and lines | What to look at |
|---|---|
| [2.tokens.md:17](../day-4/learning/2.tokens.md#L17) | Byte Pair Encoding |
| [task1_token_counts.py:30-40](../day-4/tasks/task1_token_counts.py#L30-L40) | one small class for different tokenisers |
| [task1_token_counts.py:43-64](../day-4/tasks/task1_token_counts.py#L43-L64) | `tiktoken` and a Hugging Face tokeniser |

**Answer:** A token is a piece of text, often part of a word. With **BPE** the most frequent pair of pieces is merged again and again until the vocabulary is full. Common words become one token; rare words are split; anything can still be written with bytes.
**My numbers:** English prose is about **4 characters per token** (3.8 on my long Markdown document). A leading space is part of the token: `" strawberry"` is one token, `"strawberry"` at the start was three.
**Why models struggle to count letters:** they see tokens, not letters.

### T3. Do Hindi and Hinglish cost more than English?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [task2_language_cost.py:28-38](../day-4/tasks/task2_language_cost.py#L28-L38) | the cost formula |
| [task2_language_cost.py:104-121](../day-4/tasks/task2_language_cost.py#L104-L121) | the prices are example values I can change |
| [2.tokens.md:42](../day-4/learning/2.tokens.md#L42) | why Indic scripts cost more |

**Answer:** Yes, but **how much depends on the tokeniser**. The same paragraph:

| Language | `cl100k` | `o200k` | Qwen2.5 |
|---|---|---|---|
| English | 47 | 45 | 47 |
| Hindi | 241 (5.1x) | 68 (1.5x) | 218 (4.6x) |
| Hinglish | 88 (1.9x) | 74 (1.6x) | 88 (1.9x) |

**Mistake it prevents:** "write Hinglish to save tokens" is not a rule: with `o200k` Hindi script was cheaper than Hinglish.
**Formula:** cost = messages × (input tokens × input price + output tokens × output price) ÷ 1,000,000.

### T4. What is the context window, and why does a chatbot forget?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [task5_terminal_chat.py:43-49](../day-4/tasks/task5_terminal_chat.py#L43-L49) | what is sent each turn |
| [task5_terminal_chat.py:51-62](../day-4/tasks/task5_terminal_chat.py#L51-L62) | the list is stored, and capped |
| [3.context-window.md:14](../day-4/learning/3.context-window.md#L14) | the model is stateless |

**Answer:** The context window is how much text the model can read in one request. The model is **stateless**: a chat feels continuous only because the application sends the earlier messages again every time. When a message is no longer sent, the model has no trace of it.
**My demo:** with only the last 4 messages kept, Gemini invented "You live in **Mumbai**"; the real city, Ahmedabad, was in a dropped message.

### T5. What do `temperature` and `top_p` do? Is temperature 0 deterministic?

**Look here in my code and notes:**

| File and lines | What to look at |
|---|---|
| [5.sampling-parameters.md:5](../day-4/learning/5.sampling-parameters.md#L5) | temperature |
| [5.sampling-parameters.md:21](../day-4/learning/5.sampling-parameters.md#L21) | `top_p` |
| [5.sampling-parameters.md:59](../day-4/learning/5.sampling-parameters.md#L59) | seeds and determinism |
| [task3_temperature_variance.py:46-51](../day-4/tasks/task3_temperature_variance.py#L46-L51) | how I measured similarity |

**Answer:** **Temperature** sharpens (low) or flattens (high) the probabilities. **`top_p`** keeps only the top tokens whose probabilities add up to `p`. I change one of them, not both. Temperature 0 picks the top token; it is **very stable but not guaranteed identical** (parallel hardware, batching, model updates).
**Follow-up:** *Does temperature 0 make answers correct?* No. Repeatable is not the same as true.

### T6. What are TTFT and total latency, and how do you measure them?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [task6_latency.py:57-67](../day-4/tasks/task6_latency.py#L57-L67) | a streaming request that also asks for usage |
| [task6_latency.py:73-90](../day-4/tasks/task6_latency.py#L73-L90) | the first chunk **with text** stops the TTFT clock |
| [task6_latency.py:129-131](../day-4/tasks/task6_latency.py#L129-L131) | a warm-up call first |

**Answer:** **TTFT** is the time until the first piece of text; it is what a chat user feels. **Total** is until the stream ends.
**Trap:** some chunks have no text (only a role, or only usage), so I count the first chunk whose `delta.content` is not empty.

### T7. Why can a bigger model start much later, and what hides in the token usage?

**Look here in my code and notes:**

| File and lines | What to look at |
|---|---|
| [task6_latency.py:75-76](../day-4/tasks/task6_latency.py#L75-L76) | reading `completion_tokens` from the stream |
| [task-6-latency-small-vs-large.md:36](../day-4/Notes/task-6-latency-small-vs-large.md#L36) | "What I learned" |

**Answer:** Some models **think before they answer**. For the larger model I saw `completion_tokens = 130` but `total_tokens = 1152` with 21 prompt tokens: about **1,000 hidden thinking tokens**. They cost waiting time and are billed.
**Rule:** the honest output count is `total_tokens − prompt_tokens`.

### T8. What is a hallucination, and why does it happen?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [task7_citations.py:184-195](../day-4/tasks/task7_citations.py#L184-L195) | checking a citation against two databases |
| [task7_citations.py:196-230](../day-4/tasks/task7_citations.py#L196-L230) | the verdicts |
| [7.hallucination.md:54](../day-4/learning/7.hallucination.md#L54) | how to reduce and catch it |

**Answer:** A fluent, confident statement that is not true or not supported. It happens because the model produces likely text and has no built-in check of facts; it is worst where training data is thin.
**My result:** 15 citations asked: **11 invented, 4 real with wrong details, 0 fully correct**. The DOIs were the least reliable part.

### T9. What is the difference between inference and training? What is quantisation?

**Look here in my notes:**

| File and lines | What to look at |
|---|---|
| [4.inference-vs-training.md:14](../day-4/learning/4.inference-vs-training.md#L14) | weights are frozen at inference |
| [4.inference-vs-training.md:38](../day-4/learning/4.inference-vs-training.md#L38) | what really changes a model |
| [8.local-models.md:21](../day-4/learning/8.local-models.md#L21) | quantisation |

**Answer:** **Training** changes the weights; **inference** only reads them, so my prompt teaches the model nothing permanent. **Quantisation** stores each weight with fewer bits: a 7 to 8 billion parameter model shrinks from about 15 GB (16-bit) to about 4 to 5 GB (4-bit), with a little quality loss.
**Follow-up:** *Fine-tune to add facts?* Usually no: put the facts in the prompt (retrieval).

---

## Decision-based questions

### D1. Why did you write one client with "profiles" for the local and the hosted model?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [llm_client.py:24-50](../day-4/tasks/llm_client.py#L24-L50) | the profiles: URL, key variable, model variable |
| [llm_client.py:53-63](../day-4/tasks/llm_client.py#L53-L63) | building the client |
| [llm_client.py:93-116](../day-4/tasks/llm_client.py#L93-L116) | one call function, returning text, tokens and time |

- **Choice:** both speak the OpenAI-compatible shape, so only `base_url`, key and model differ.
- **Why:** switching models is configuration, not code, and I can compare them with the same measurement.
- **Cost:** I only use what the common shape offers; provider-specific features need extra code.
- **Safety:** keys live in `.env`, which is not committed, and are never printed.
- **Where it went later:** this became the `LLMClient` layer of `ai-service` (Day 6).

### D2. A profile has no key. Why skip it instead of crashing?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [llm_client.py:20-21](../day-4/tasks/llm_client.py#L20-L21) | my own error class |
| [llm_client.py:57-62](../day-4/tasks/llm_client.py#L57-L62) | empty key raises it, with a clear message |
| [task6_latency.py:140-145](../day-4/tasks/task6_latency.py#L140-L145) | skip on missing config, stop that model on an API error |

- **Choice:** raise a specific error and catch it per model.
- **Why:** a comparison script should still measure the models that work.
- **Cost:** a skipped model can be overlooked, so the message must be visible.
- **When I would crash:** in a service that cannot work without that key: fail at startup (Day 3).
- **Bug I met:** `GEMINI_MODEL=` in `.env` loads as an **empty string**, so the variable exists and `setdefault` did nothing.

### D3. Which temperature do you choose, and how did you decide?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [task3_temperature_variance.py:30-43](../day-4/tasks/task3_temperature_variance.py#L30-L43) | one call with a given temperature |
| [task3_temperature_variance.py:101-127](../day-4/tasks/task3_temperature_variance.py#L101-L127) | distinct answers, similarity, length |

- **Choice:** **low** for facts, extraction and classification; **higher** when I want variety.
- **Evidence:** "capital of Australia": at 0, 5 of 5 correct; at 0.7, 4 of 5; at 1.4, **2 of 5**, with invented places. A coffee shop name: 1 distinct answer at 0, 5 at 1.4.
- **Limits:** 5 calls, one run, a tiny local model (`gemma3:270m`). The pattern is the lesson, not the numbers.

### D4. Your chat gets long and expensive. What do you do with the history?

**Look here in my code and notes:**

| File and lines | What to look at |
|---|---|
| [task5_terminal_chat.py:58-61](../day-4/tasks/task5_terminal_chat.py#L58-L61) | the cap: `history[-cap:]` |
| [3.context-window.md:50](../day-4/learning/3.context-window.md#L50) | the strategies and their trade-offs |

- **What I built:** keep the last N messages. The system prompt is always added on top, outside the cap.
- **Evidence:** without a cap, prompt tokens grew from 26 to 113 over six turns; with the cap they stayed near 55.
- **Cost:** facts are lost, and the model may **invent** them instead of saying it does not know.
- **Better options:** summarise old turns; pin important facts; retrieve only what is relevant.
- **Detail:** trim after a full exchange, so the list does not start with an assistant message.

### D5. Small model or large model: how do you choose?

**Look here in my code and notes:**

| File and lines | What to look at |
|---|---|
| [task6_latency.py:147-160](../day-4/tasks/task6_latency.py#L147-L160) | medians over several runs |
| [task-6-latency-small-vs-large.md:20](../day-4/Notes/task-6-latency-small-vs-large.md#L20) | the results |
| [6.model-landscape.md:86](../day-4/learning/6.model-landscape.md#L86) | the questions I ask |

- **Choice:** the **smallest model that passes my tests**; a larger one only for hard tasks.
- **Evidence (median of 3 runs):** small hosted: TTFT 1.28 s, total 2.26 s. Large: 4.58 s and 5.73 s. A 31B model: 23 s and 36 s.
- **Cost:** a small model is weaker at hard reasoning and at judging its own certainty.
- **Honest limits:** 3 runs at one time of day; one first run took 35 s.
- **Also learned:** a model in the provider's list may still fail (404, 429, 503), so I test it with one small call.

### D6. You cannot trust the model's facts. What do you do about it in an app?

**Look here in my code and notes:**

| File and lines | What to look at |
|---|---|
| [task7_citations.py:36-50](../day-4/tasks/task7_citations.py#L36-L50) | the plain prompt and the careful prompt |
| [task7_citations.py:80-91](../day-4/tasks/task7_citations.py#L80-L91) | comparing titles and names |
| [task-7-citations-hallucination-test.md:83](../day-4/Notes/task-7-citations-hallucination-test.md#L83) | how to verify a citation |

- **Choices:** give the model the sources (retrieval) instead of asking it to remember; let it say "I don't know"; **check by code** what can be checked; do not show unverified facts as facts.
- **Evidence:** only the larger model used the permission to return nothing (`[]`); the small ones invented anyway. A DOI that opens is not proof: it must open the **same** paper.
- **Cost:** retrieval and checks add time and work.
- **Honest limit:** my own checker had a hole (right title, wrong DOI was marked real) until I fixed it. The checker needs checking too.

---

## Quick revision card
| Topic | One line to remember |
|---|---|
| LLM | predicts the next token |
| Token | about 4 characters of English |
| Hindi | 1.5x to 5x the tokens, depending on the tokeniser |
| Memory | the app re-sends history; the model keeps nothing |
| Temperature | low for facts, higher for variety |
| Temperature 0 | stable, not guaranteed, not "true" |
| TTFT | first chunk with text |
| Thinking tokens | `total − prompt` |
| Hallucination | likely is not verified |
| Quantisation | fewer bits, smaller model |
