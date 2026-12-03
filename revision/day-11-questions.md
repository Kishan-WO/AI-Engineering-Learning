# Revision, Day 11: ingestion, parsing and chunking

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

### T1. Walk me through the ingestion pipeline.

**Look here:**

| File and lines | What to look at |
|---|---|
| [ingest.py:39-60](../../ai-service/src/ai_service/api/v1/ingest.py#L39-L60) | `POST /ingest`: a file or a link |
| [worker.py:50-74](../../ai-service/src/ai_service/worker.py#L50-L74) | the worker job |
| [ingestion.py:150-259](../../ai-service/src/ai_service/services/ingestion.py#L150-L259) | the stages in order |
| [1.the-rag-pipeline.md:5-36](../day-11/learning/1.the-rag-pipeline.md#L5-L36) | offline path against online path |

**Answer:** the API stores the file and a job row, puts the **job id** on the queue and returns. The worker then runs: fetch (for links) → parse → clean → chunk → embed → upsert, and records the stage and status.

**Why a worker:** embedding a document takes seconds to minutes; a web request should not wait or fail on it.

**Security detail:** the tenant and document come from the job's row in the database, never from the queue message.

### T2. Explain your three chunkers.

**Look here:**

| File and lines | What to look at |
|---|---|
| [chunking.py:138-155](../../ai-service/src/ai_service/services/chunking.py#L138-L155) | fixed size with overlap |
| [chunking.py:158-190](../../ai-service/src/ai_service/services/chunking.py#L158-L190) | recursive: paragraph, sentence, word |
| [chunking.py:349-372](../../ai-service/src/ai_service/services/chunking.py#L349-L372) | Markdown structure |
| [README.md:473-500](../../ai-service/notes/day-11/README.md#L473-L500) | the three compared on 234 documents |

| Chunker | Cuts at | Chunks (400 tokens, 60 overlap) | Weakness |
|---|---|---|---|
| Fixed size | between words | 3,632 | ignores meaning |
| Recursive | the biggest boundary that fits | 3,704 | does not know headings or tables |
| Markdown | sections, then blocks | 4,578 | more, smaller chunks (177 under 50 tokens) |

**Number to remember:** of 28 Markdown tables, 14 were not whole in any chunk with fixed size, 4 with the other two.

### T3. How do you make chunks at most 400 tokens with overlap, without cutting words?

**Look here:**

| File and lines | What to look at |
|---|---|
| [chunking.py:23-38](../../ai-service/src/ai_service/services/chunking.py#L23-L38) | a chunk keeps its position in the text |
| [chunking.py:92-135](../../ai-service/src/ai_service/services/chunking.py#L92-L135) | `_pack` |
| [tokenizer.py:26-37](../../ai-service/src/ai_service/services/tokenizer.py#L26-L37) | counting with a real tokenizer |

**Answer:** the text is turned into whole units (words, sentences, paragraphs) with token counts. Units are packed until the limit, the piece is **counted again** and shrunk if needed, then the next chunk steps back a few whole units for the overlap, always moving forward.

**Mistakes it prevents:** counting characters instead of tokens; an endless loop when the overlap is as big as the chunk; a chunk that adds nothing new.

**Detail:** every chunk is an exact slice of the document (`start`, `end`), so it can be cited.

### T4. What are contextual headers?

**Look here:**

| File and lines | What to look at |
|---|---|
| [chunking.py:34-38](../../ai-service/src/ai_service/services/chunking.py#L34-L38) | `embedding_text` against `text` |
| [chunking.py:379-400](../../ai-service/src/ai_service/services/chunking.py#L379-L400) | building the header |

**Answer:** the document title and section path put in front of the chunk **for embedding only**.

```text
embedded:  Settings > Environment variables \n\n <chunk text>
stored:    <chunk text>
```

**Why:** a chunk like "the default is 40" has no idea what it is about.

**Honest status:** it is built, off by default, and its effect on search was **not measured** on Day 11.

### T5. What makes ingestion idempotent?

**Look here:**

| File and lines | What to look at |
|---|---|
| [chunk_save.py:43-73](../../ai-service/src/ai_service/services/chunk_save.py#L43-L73) | pipeline version, text hash, chunk id |
| [chunk_save.py:88-112](../../ai-service/src/ai_service/services/chunk_save.py#L88-L112) | "is this document up to date?" |
| [01-idempotent-ingestion-explained.md:5-37](../day-11/Notes/01-idempotent-ingestion-explained.md#L5-L37) | three hashes, three questions |

**Answer:** running it again gives the same table.

| Hash | Question it answers |
|---|---|
| file hash | is it the same file? |
| pipeline version | would I process it the same way (parser, cleaner, chunker, sizes, model)? |
| chunk id (document, version, position, text hash) | is it the same chunk? |

Same file, same version and all chunks present → **nothing is done**, no embedding call.

### T6. A document changes. How are old chunks replaced safely?

**Look here:**

| File and lines | What to look at |
|---|---|
| [chunk_save.py:115-139](../../ai-service/src/ai_service/services/chunk_save.py#L115-L139) | reuse vectors of unchanged text |
| [chunk_save.py:162-243](../../ai-service/src/ai_service/services/chunk_save.py#L162-L243) | `save_chunks` |
| [ingestion.py:234-252](../../ai-service/src/ai_service/services/ingestion.py#L234-L252) | one transaction, with a last check |

**Answer:** in **one transaction**: lock the document row, delete rows that are not in the new set, insert new ones, leave unchanged ones untouched, mark the job succeeded, commit.

**Why one transaction:** a search never sees half of the old and half of the new version.

**Race handled:** if the stored file changed while the job ran, nothing is committed and the job is retried.

**Cost saver:** text that already has a vector from the same model is not embedded again.

### T7. How do retries and failures work in the worker?

**Look here:**

| File and lines | What to look at |
|---|---|
| [ingestion.py:294-318](../../ai-service/src/ai_service/services/ingestion.py#L294-L318) | temporary against permanent |
| [worker.py:59-74](../../ai-service/src/ai_service/worker.py#L59-L74) | retry later, give up, time limit |
| [ingestion_jobs.py:82-92](../../ai-service/src/ai_service/services/ingestion_jobs.py#L82-L92) | a finished job cannot start again |
| [test_ingestion.py:255-317](../../ai-service/tests/test_ingestion.py#L255-L317) | failure cases |

**Answer:** temporary problems (rate limit, network, lost database connection) are retried with a growing pause. Permanent ones (bad file, blocked link) fail once with a readable reason. An unknown error says nothing private to the user, and the log records where it happened, not the message.

**Detail they like:** my time limit is inside the job. If the queue library killed it, nobody would write "failed" and the job would say "running" for ever.

### T8. `POST /ingest` accepts a link. What is the risk, and how did you handle it?

**Look here:**

| File and lines | What to look at |
|---|---|
| [url_fetch.py:68-91](../../ai-service/src/ai_service/services/url_fetch.py#L68-L91) | is the address public? |
| [url_fetch.py:94-113](../../ai-service/src/ai_service/services/url_fetch.py#L94-L113) | checks without the network |
| [url_fetch.py:121-149](../../ai-service/src/ai_service/services/url_fetch.py#L121-L149) | check every address, then pin it |
| [test_url_fetch.py:176-243](../../ai-service/tests/test_url_fetch.py#L176-L243) | the tests |

**Answer:** **SSRF**: a user could make my server request internal addresses such as `127.0.0.1` or a cloud metadata address.

**Defence:** only http and https on the standard ports, no user name in the link; resolve the name and require **every** address to be public; connect to that checked address (so the name cannot change in between); check every redirect again; limit size and time.

**Honest limit:** a real download from the internet through a link was not tested on Day 11.

---

## Decision-based questions

### D1. ARQ or Celery?

**Look here:**

| File and lines | What to look at |
|---|---|
| [README.md:631-680](../../ai-service/notes/day-11/README.md#L631-L680) | the comparison before installing |
| [worker.py:50-58](../../ai-service/src/ai_service/worker.py#L50-L58) | an id goes in, one word comes out |

**Decision:** ARQ.

**Why:** it runs `async def` jobs naturally and adds 3 packages. Celery 5.7.0 adds 15 and does not run async tasks by itself.

**Cost:** ARQ is in maintenance mode (critical security fixes only), and it holds the Redis client below version 6.

**When differently:** a big team, scheduling and routing needs, or if ARQ stops being maintained. The job logic is in a service, so the queue can be swapped.

### D2. Where do you keep the uploaded file until the worker reads it?

**Look here:**

| File and lines | What to look at |
|---|---|
| [README.md:802-841](../../ai-service/notes/day-11/README.md#L802-L841) | the three options |
| [document_file.py:1-30](../../ai-service/src/ai_service/db/models/document_file.py#L1-L30) | the table |

**Decision:** PostgreSQL, in its own table.

**Why:** the file, document and job are saved in **one transaction**, deleting a document cascades to the file, and tenant isolation works as everywhere else. 20 MB took 148 ms to write and 69 ms to read.

**Cost:** the database and its backups grow.

**When object storage:** large or very many files, or several servers.

### D3. Which chunker and size would you use, and how sure are you?

**Look here:**

| File and lines | What to look at |
|---|---|
| [chunking.py:19-20](../../ai-service/src/ai_service/services/chunking.py#L19-L20) | 400 tokens, 60 overlap |
| [chunk_stage.py:56-63](../../ai-service/src/ai_service/services/chunk_stage.py#L56-L63) | `auto` chooses by file kind |
| [3.chunking-strategies.md:11-23](../day-11/learning/3.chunking-strategies.md#L11-L23) | the size trade-off |

**Decision:** `auto`: the Markdown chunker for Markdown, recursive for PDF and text; 400 tokens with 15% overlap.

**Why:** it keeps paragraphs and most tables whole.

**How sure:** on Day 11 only structural numbers existed (tables whole, paragraphs cut). Search quality was not measured then; that came on Day 12. Say this clearly.

**Trade-off:** small chunks match precisely but lose context; large chunks carry context but blur the vector.

### D4. How did you prove "running it again changes nothing"?

**Look here:**

| File and lines | What to look at |
|---|---|
| [README.md:2144-2215](../../ai-service/notes/day-11/README.md#L2144-L2215) | the whole corpus twice |

**Answer:** I ingested 234 documents (4,683 chunks, 1,403,236 tokens), then the same files again.

| Second run | Value |
|---|---|
| Chunks written | 0 |
| Requests to the embedding service | 0 (a fake service counted them) |
| Fingerprint over every column of every row | identical |

**Why a fingerprint:** equal row counts would not notice a changed row. I checked that changing one chunk changes the fingerprint.

**Limit:** this is for unchanged files and settings; a new chunker version re-processes on purpose.

### D5. Your parser produced bad output. What are the worst failures?

**Look here:**

| File and lines | What to look at |
|---|---|
| [parsing-failure-catalogue.md:7-28](../../ai-service/notes/day-11/parsing-failure-catalogue.md#L7-L28) | all 18 with their state |
| [parsing-failure-catalogue.md:31-47](../../ai-service/notes/day-11/parsing-failure-catalogue.md#L31-L47) | the scanned page |
| [parsing-failure-catalogue.md:170-173](../../ai-service/notes/day-11/parsing-failure-catalogue.md#L170-L173) | what I take from it |

**Answer:** the **silent** ones.
- A scanned page inside a normal PDF disappears and the job still succeeds.
- A large table is cut without its header row.
- A chunk around a missing page claims that page.

**Decision:** `pypdf` only, no OCR, record the failures.

**What I would do next:** show a warning on the job when pages are empty, add OCR, repeat table headers, then try a layout-aware parser and compare on the same pages.

### D6. The plan asked you to break a table on purpose. What happened?

**Look here:**

| File and lines | What to look at |
|---|---|
| [README.md:2371-2403](../../ai-service/notes/day-11/README.md#L2371-L2403) | the questions and the rule, written first |
| [README.md:2404-2453](../../ai-service/notes/day-11/README.md#L2404-L2453) | the result |

**Answer:** I did not need to force it: the normal chunk size had already split 4 tables.

| | Top 5 | Top 10 (looked at afterwards) |
|---|---|---|
| 7-row table | 0 rows | 5 rows, no dictionary field |
| 22-row table | 0 rows | 8 rows, none of the 11 `pydantic.v1` rows |

**What makes it dangerous:** an answer from the top 10 would be confidently incomplete.

**Honesty point:** my rule was about the top 5; the top 10 look was added after seeing it, and I said so. The questions were not reworded.

### D7. What is not finished or not safe in this pipeline?

**Look here:**

| File and lines | What to look at |
|---|---|
| [README.md:2471-2478](../../ai-service/notes/day-11/README.md#L2471-L2478) | open at the end of the day |
| [parsing-failure-catalogue.md:158-169](../../ai-service/notes/day-11/parsing-failure-catalogue.md#L158-L169) | failures around the parser |

**Answer:**
- A job that stays `queued` is never picked up again.
- No limit on uploads per tenant.
- A failed ingestion leaves an empty document.
- Ingestion does not update Qdrant.
- The largest textbook is over the 20 MB limit.

**How to say it:** name the gap, its effect and the fix (a sweeper for old queued jobs, a per-tenant quota, hiding documents whose first ingestion failed).

---

## Quick revision card

| Topic | One line |
|---|---|
| Pipeline | fetch, parse, clean, chunk, embed, upsert in a worker |
| Chunkers | fixed, recursive, Markdown; 400 tokens, 60 overlap |
| Headers | embedded with the chunk, not stored as its text |
| Idempotency | file hash, pipeline version, stable chunk id |
| Replace | one transaction with a row lock |
| Failures | retry temporary, fail permanent, say nothing private |
| SSRF | public addresses only, pin, re-check redirects |
| Queue and files | ARQ; files in PostgreSQL |
| Proof | second run: 0 writes, identical fingerprint |
| Weak spots | silent scan pages, cut tables, stuck queued jobs |
