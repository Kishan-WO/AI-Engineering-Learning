# Ingestion, step by step through the code

How a file or link becomes searchable chunks. Line numbers are as of 4 Dec 2026 on `main`. The links work on my PC.

## 0. The whole map

```text
API process                          Worker process
POST /ingest                         startup()                      (once)
  save document, file, job             └ builds IngestionDeps
  commit, put job_id on Redis  ───►  ingest_document(ctx, job_id)   time limit, retries
                                       └ run_ingestion()            sorts errors
                                           └ _work()                the stages
                                               start_job
                                               fetch   (links only)  _fetch → fetch_url
                                               parse                 parse_file
                                               clean                 clean_document
                                               chunk                 chunk_document
                                               embed                 _vectors → embed_passages
                                               upsert                save_chunks
```

The API side (`POST /ingest`) only accepts the file. Everything below is the **worker**.

### Python words used often

| Code | Meaning (with the JavaScript idea) |
|---|---|
| `async def`, `await` | as in JavaScript |
| `async with x as y:` | open something and **always** close it, like `try/finally` |
| `await asyncio.to_thread(f, a)` | run a slow normal function in another thread, so the event loop stays free |
| `_name` | private by convention |
| `@dataclass(frozen=True)` | a small read-only object, like a typed object you may not change |
| `raise X from exc` | throw X and remember the original error |

---

## 1. Worker startup

[worker.py:88-105](../../ai-service/src/ai_service/worker.py#L88-L105)

### `startup(ctx)`: runs once when the worker starts

| Line | Code | Why |
|---|---|---|
| 89 | `settings = get_settings()` | read the config |
| 90 | `setup_logging(...)` | JSON logging |
| 91 | `quiet_libraries()` | stop libraries from logging private data |
| 94 | `create_async_engine(..., hide_parameters=True)` | the database pool; errors never show values (they are document texts) |
| 95 | `ctx["engine"] = engine` | keep it to close later |
| 96-103 | `ctx["deps"] = IngestionDeps(...)` | one bag of tools for all jobs |
| 104-105 | the Qdrant warning | ingestion writes to PostgreSQL only |

`IngestionDeps` ([ingestion.py:91-101](../../ai-service/src/ai_service/services/ingestion.py#L91-L101)) holds `sessions` (database), `http`, `settings`, `counter` (tokenizer), `pacer` (rate limit), `sleep` and `fetch`. The last two are fields so tests can pass fakes. This is **dependency injection**.

### `quiet_libraries()` ([worker.py:77-85](../../ai-service/src/ai_service/worker.py#L77-L85))
`pypdf` warnings can quote bytes of a user's file, so only critical ones are logged. HTTP libraries are made quieter, and ARQ's lines are not printed twice.

### `shutdown(ctx)` ([worker.py:108-110](../../ai-service/src/ai_service/worker.py#L108-L110))
Closes the HTTP client and the database pool.

### `find_tokenizer_file` and `load_token_counter` ([tokenizer.py:39-58](../../ai-service/src/ai_service/services/tokenizer.py#L39-L58))
The first uses `TOKENIZER_PATH`, else the copy in the Hugging Face cache, and fails with a clear message if there is none. The second loads it **once** (`lru_cache`), because the file is about 17 MB.

`BgeM3TokenCounter` ([tokenizer.py:26-36](../../ai-service/src/ai_service/services/tokenizer.py#L26-L36)) has two methods: `offsets(text)` gives where each token starts and ends; `count(text)` gives how many there are.

### `WorkerSettings` ([worker.py:113-133](../../ai-service/src/ai_service/worker.py#L113-L133))
What ARQ reads: the job functions (`ping`, `ingest_document`), startup and shutdown, queue name, Redis address, how many jobs at once, and a health check every 10 s.

---

## 2. The job wrapper: `ingest_document`

[worker.py:50-74](../../ai-service/src/ai_service/worker.py#L50-L74)

| Line | Code | Meaning |
|---|---|---|
| 50 | `ingest_document(ctx, job_id: str)` | ARQ passes `ctx`; the queue gave only an id |
| 57 | `deps = ctx["deps"]` | the tools from startup |
| 58 | `uuid.UUID(job_id)` | text to a real id |
| 59 | `limit = ...INGEST_TIMEOUT_SECONDS` | my time limit |
| 61-62 | `async with asyncio.timeout(limit)` | run the work, cancel if too long |
| 63 | `except RetryableIngestion` | a temporary problem |
| 64-66 | last try → `give_up` | mark `failed`, stop |
| 67-69 | `raise Retry(defer=pause)` | ask ARQ to run it again in 30 s × attempt |
| 70-72 | `if not timer.expired(): raise` | a `TimeoutError` from something else is passed on |
| 73-74 | my limit expired → `failed` | otherwise the row would say `running` for ever |

ARQ's own limit is 60 s longer (line 122), so mine fires first.

---

## 3. Sorting errors: `run_ingestion`, `_is_temporary`, `give_up`

### `run_ingestion` ([ingestion.py:294-318](../../ai-service/src/ai_service/services/ingestion.py#L294-L318))

| Lines | Error | Result |
|---|---|---|
| 295-296 | none | return what `_work` returns |
| 297-302 | embedding busy, file changed, download busy | turned into `RetryableIngestion` |
| 303-304 | already retryable | pass it up |
| 305-309 | known permanent error (bad file, blocked link, refused request) | `failed` with its safe message |
| 310-314 | unknown error | log **where** it happened and the type, never the message |
| 315-316 | database connection trouble | retry |
| 317-318 | anything else | `failed`: "The document could not be processed." |

### `_is_temporary` ([ingestion.py:104-108](../../ai-service/src/ai_service/services/ingestion.py#L104-L108))
True for connection and timeout errors. A statement that the database refuses is **not** temporary.

### `give_up` ([ingestion.py:111-115](../../ai-service/src/ai_service/services/ingestion.py#L111-L115))
Opens a session, calls `fail_job`, commits.

### The four outcomes
`"succeeded"`, `"up_to_date"` (nothing to do), `"failed"`, `"skipped"` (someone else finished it).

---

## 4. The stages: `_work`

[ingestion.py:150-259](../../ai-service/src/ai_service/services/ingestion.py#L150-L259)

### 4.1 Start the job (lines 151-163)

| Line | Meaning |
|---|---|
| 152 | open a database session |
| 154-156 | read the stage where the last attempt stopped, **before** it is cleared |
| 157-158 | `start_job`; `False` means finished or missing, so `skipped` |
| 159 | commit: everyone now sees `running` |
| 161-163 | read tenant, document, kind and source **from the row** |

`start_job` ([ingestion_jobs.py:82-92](../../ai-service/src/ai_service/services/ingestion_jobs.py#L82-L92)): allowed from `queued` or `running`; sets `running`, clears the stage, adds 1 to `attempts`, keeps the first `started_at`.

### 4.2 A link job without a document (lines 165-171)
If an earlier attempt was already past `fetch` but there is no document now, it was deleted: fail, do not create it again. Otherwise `_fetch`.

### 4.3 Load the stored file (lines 173-187)
`get_file` ([file_store.py](../../ai-service/src/ai_service/services/file_store.py)) selects the bytes by document **and** tenant. No file means `failed`. The title the user gave is read from the document's metadata.

### 4.4 Already done? (lines 189-202)

| Line | Meaning |
|---|---|
| 189 | `_enter(..., "parse")` records the stage |
| 190 | `pipeline_for`: everything that decides the chunks |
| 192-199 | `is_up_to_date`? |
| 200-202 | yes: succeed with 0 chunks written, **no parsing and no embedding** |

`_enter` ([ingestion.py:118-121](../../ai-service/src/ai_service/services/ingestion.py#L118-L121)) calls `set_stage` and commits at once, so `GET /ingest/{id}` can show progress.

`pipeline_for` ([chunk_save.py:43-58](../../ai-service/src/ai_service/services/chunk_save.py#L43-L58)) returns a dictionary: parser, kind, cleaner version, chunker and version, sizes, headers on or off, embedding model, dimensions.

`pipeline_version` ([chunk_save.py:61-63](../../ai-service/src/ai_service/services/chunk_save.py#L61-L63)): that dictionary as sorted JSON, hashed, first 16 characters. Change any setting and the version changes.

`is_up_to_date` ([chunk_save.py:88-112](../../ai-service/src/ai_service/services/chunk_save.py#L88-L112)): the same file hash, version and title, **and** the number of stored chunks equals the recorded number.

### 4.5 Parse, clean, chunk (lines 204-223)
Each runs in a thread (`to_thread`) because it uses the CPU.

### 4.6 Embed (lines 225-228)
`embedding_text` is the chunk text, with the header in front if headers are on.

### 4.7 Save (lines 230-259)

| Line | Meaning |
|---|---|
| 232-242 | `save_chunks` writes, **without committing** |
| 244-246 | read the hash of the file stored **now** |
| 247-248 | it changed: raise; leaving without commit undoes everything |
| 249-250 | `succeed_job` returns `False`: someone else finished, so skip |
| 251 | one commit: chunks and `succeeded` appear together |
| 252-259 | log the counts |

---

## 5. Fetch (links only)

### `_fetch` ([ingestion.py:124-147](../../ai-service/src/ai_service/services/ingestion.py#L124-L147))
1. Record stage `fetch`.
2. Download, with **no database session open**.
3. `save_document_file` with the link as `source`.
4. `attach_document` gives the job its document. If it returns `False`, leave without commit.
5. Commit. On `IntegrityError` (another job saved the same file) retry.

`attach_document` ([ingestion_jobs.py:95-107](../../ai-service/src/ai_service/services/ingestion_jobs.py#L95-L107)) updates only a `running` job that has **no** document yet.

### `fetch_url` ([url_fetch.py:203-258](../../ai-service/src/ai_service/services/url_fetch.py#L203-L258))

| Step | What happens |
|---|---|
| `parse_url(url)` | checks without the network |
| new `AsyncClient(trust_env=False)` | no proxies, cookies or logins from the machine |
| `asyncio.timeout(total_seconds)` | 30 s in total |
| loop, at most 5 redirects + 1 | redirects are followed **by hand** |
| `checked_address` | resolve the name; every address must be public |
| `_pinned_request` | connect to exactly that address |
| redirect | `parse_url` again on the new link |
| 429 or 5xx | temporary error |
| other non-200 | permanent error |
| `_read`, `_file_kind`, `_filename` | get the bytes, decide the type and name |

### Its helpers

| Function | What it does |
|---|---|
| [`is_public_address`](../../ai-service/src/ai_service/services/url_fetch.py#L68-L91) | `False` for private, loopback, link-local and reserved addresses, also an IPv4 hidden inside an IPv6 one |
| [`parse_url`](../../ai-service/src/ai_service/services/url_fetch.py#L94-L113) | length, bad characters, only http/https, a host, no user:password, standard ports |
| [`system_resolver`](../../ai-service/src/ai_service/services/url_fetch.py#L116-L118) | asks the operating system for the IP addresses |
| [`checked_address`](../../ai-service/src/ai_service/services/url_fetch.py#L121-L133) | refuses if **any** address is not public; returns the first |
| [`_pinned_request`](../../ai-service/src/ai_service/services/url_fetch.py#L136-L149) | URL uses the IP, but `Host` and the TLS name stay the real name |
| [`_read`](../../ai-service/src/ai_service/services/url_fetch.py#L183-L200) | refuses compressed answers and anything over the limit, counting real bytes |
| [`_file_kind`](../../ai-service/src/ai_service/services/url_fetch.py#L152-L172) | `.pdf`, `.md` or `.txt` from the content type; a web page is refused; a PDF must start with `%PDF-` |
| [`_filename`](../../ai-service/src/ai_service/services/url_fetch.py#L175-L180) | a safe file name from the path, at most 200 characters, `download` if empty |

---

## 6. Parse

[parsing.py:25-57](../../ai-service/src/ai_service/services/parsing.py#L25-L57)

### `kind_of(filename)`
Looks up the suffix in `_KINDS`; unknown means `UnsupportedFileTypeError`.

### `parse_file(filename, data)`

| Line | Meaning |
|---|---|
| 41 | find the kind |
| 44 | `PdfReader(io.BytesIO(data))`: read bytes as if they were a file |
| 45-46 | encrypted PDFs are refused |
| 47 | one string per page; `or ""` for a page with no text |
| 48-51 | any `pypdf` failure becomes "could not be read" |
| 54 | `utf-8-sig` decodes and removes a byte-order mark |
| 57 | a text file is one "page" |

It returns `ParsedDocument(kind, pages, parser)`.

---

## 7. Clean

### `clean_document` ([cleaning.py:145-175](../../ai-service/src/ai_service/services/cleaning.py#L145-L175))

| Lines | Meaning |
|---|---|
| 146 | `done` counts what each rule did |
| 147 | clean characters on every page |
| 149-152 | **PDF:** tidy, remove running headers and page numbers, join hyphenated words |
| 153-154 | **Markdown:** `clean_markdown` |
| 155 | tidy again |
| 157-165 | join pages with a blank line, remember where each page starts and ends; note empty pages |
| 166-167 | no text at all: error |
| 169-175 | return text, page positions and a report |

The page positions let a citation say "page 4".

### Helpers

| Function | What it does | Example |
|---|---|---|
| [`_clean_characters`](../../ai-service/src/ai_service/services/cleaning.py#L54-L65) | expands ligatures, unifies line ends, drops invisible and control characters, normalises Unicode | `ﬁ` → `fi` |
| [`_tidy_lines`](../../ai-service/src/ai_service/services/cleaning.py#L68-L70) | removes trailing spaces; at most one blank line | |
| [`_edge_positions`](../../ai-service/src/ai_service/services/cleaning.py#L73-L76) | the first 2 and last 2 non-empty lines of a page | where headers live |
| [`_line_key`](../../ai-service/src/ai_service/services/cleaning.py#L79-L81) | replaces numbers with `#` | `Chapter 3 Page 12` → `Chapter # Page #` |
| [`_remove_running_lines`](../../ai-service/src/ai_service/services/cleaning.py#L84-L112) | a line repeated on at least 3 pages and 40% of them is a header or footer; a bare number that rises with the pages is a page number | |
| [`_join_hyphenated`](../../ai-service/src/ai_service/services/cleaning.py#L115-L142) | repairs words broken at a line end | `curricu-`/`lum` → `curriculum` |

How `_join_hyphenated` decides: keep the hyphen inside a longer hyphenated word; join if the joined word appears elsewhere; else keep it if the hyphenated form appears elsewhere or the prefix or ending is a known one; otherwise join.

### Markdown: `clean_markdown` ([markdown_cleaning.py:121-156](../../ai-service/src/ai_service/services/markdown_cleaning.py#L121-L156))
Line by line, **never changing code blocks** with these rules: removes include lines and tool directives, rewrites `///` and `!!!` note boxes to `Note: ...`, removes `{ #heading-id }`.

| Helper | What it does |
|---|---|
| [`_fence_after`](../../ai-service/src/ai_service/services/markdown_cleaning.py#L34-L41) | tracks whether we are inside a code block |
| [`_remove_front_matter`](../../ai-service/src/ai_service/services/markdown_cleaning.py#L44-L54) | removes the `---` settings block at the top, only if it really looks like one |
| [`_comment_end`](../../ai-service/src/ai_service/services/markdown_cleaning.py#L57-L69) | finds where `<!--` closes |
| [`_remove_comments`](../../ai-service/src/ai_service/services/markdown_cleaning.py#L72-L97) | removes HTML comments, not those in inline code or code blocks |
| [`_paired_slash_lines`](../../ai-service/src/ai_service/services/markdown_cleaning.py#L100-L114) | finds `///` boxes that have an opening and a closing |
| [`_label`](../../ai-service/src/ai_service/services/markdown_cleaning.py#L117-L118) | builds `Note: Title` |

---

## 8. Chunk

### `chunk_document` ([chunk_stage.py:91-122](../../ai-service/src/ai_service/services/chunk_stage.py#L91-L122))

| Lines | Meaning |
|---|---|
| 101 | decide the title |
| 102 | decide the chunker |
| 103-108 | run it with the token sizes |
| 109-112 | outside Markdown, drop headings (a `#` line is not a heading there) |
| 113-117 | add contextual headers if the option is on |
| 118-122 | return title, chunker used and chunks with page numbers |

| Helper | What it does |
|---|---|
| [`choose_chunker`](../../ai-service/src/ai_service/services/chunk_stage.py#L56-L61) | `auto`: Markdown files → markdown, others → recursive |
| [`document_title`](../../ai-service/src/ai_service/services/chunk_stage.py#L74-L82) | user's title, else the first `#` heading, else the file name |
| [`_title_from_filename`](../../ai-service/src/ai_service/services/chunk_stage.py#L64-L71) | `strict_mode.md` → `Strict Mode` |
| [`pages_of`](../../ai-service/src/ai_service/services/chunk_stage.py#L85-L88) | which pages a chunk overlaps |

### The shared building blocks

A **unit** is a piece that is not cut: a word, sentence, paragraph or block. It has `start`, `end`, `tokens`.

| Function | What it does |
|---|---|
| [`_units`](../../ai-service/src/ai_service/services/chunking.py#L49-L74) | every word with its token count, tokenizing once; a giant "word" is cut between tokens |
| [`_split_unit`](../../ai-service/src/ai_service/services/chunking.py#L77-L82) | cuts a unit in the middle, last resort |
| [`_check_sizes`](../../ai-service/src/ai_service/services/chunking.py#L85-L89) | limit at least 1; overlap smaller than the limit |

### `_pack`: units into chunks ([chunking.py:92-135](../../ai-service/src/ai_service/services/chunking.py#L92-L135))

1. Take whole units while the sum fits.
2. Make sure the chunk adds at least one **new** unit.
3. Count the real piece again. Too big? Drop a new unit, else drop overlap, else split the unit.
4. Save the chunk with its positions.
5. Step back a few whole units (up to 60 tokens) for the overlap, but always move forward.

```text
units:   A B C D E F      limit fits 3, overlap 1
chunks:  [A B C] [C D E] [E F]
```

### The three chunkers

| Function | How |
|---|---|
| [`fixed_size_chunks`](../../ai-service/src/ai_service/services/chunking.py#L138-L153) | `_units` (words), then `_pack` |
| [`recursive_chunks`](../../ai-service/src/ai_service/services/chunking.py#L193-L215) | `_pieces`, then `_pack` |
| [`markdown_chunks`](../../ai-service/src/ai_service/services/chunking.py#L349-L369) | for each section: `_section_units`, then `_pack`; overlap never leaves the section |

[`_pieces`](../../ai-service/src/ai_service/services/chunking.py#L166-L190) is **recursive**: if the text fits, keep it; else split at paragraphs; a piece still too big is split at sentences (also the Hindi `।`), then words, then tokens.

### Markdown helpers

| Function | What it does |
|---|---|
| [`_lines`](../../ai-service/src/ai_service/services/chunking.py#L235-L240) | every line with its position |
| [`markdown_blocks`](../../ai-service/src/ai_service/services/chunking.py#L243-L288) | splits into heading, code, table and text blocks |
| [`_sections`](../../ai-service/src/ai_service/services/chunking.py#L291-L309) | groups blocks under their heading path |
| [`_section_units`](../../ai-service/src/ai_service/services/chunking.py#L312-L346) | whole section if it fits; else blocks; long code and tables cut between lines; headings stay with the first text |
| [`add_contextual_headers`](../../ai-service/src/ai_service/services/chunking.py#L388-L405) | gives each chunk `Title > Section` |
| [`contextual_header`](../../ai-service/src/ai_service/services/chunking.py#L379-L385) | joins the parts, not repeating the title |
| [`_comparable`](../../ai-service/src/ai_service/services/chunking.py#L375-L376) | compares titles ignoring `*`, `_`, backticks and capitals |

---

## 9. Embed

### `_vectors` ([ingestion.py:262-291](../../ai-service/src/ai_service/services/ingestion.py#L262-L291))

| Lines | Meaning |
|---|---|
| 265-272 | ask the database which texts already have a vector |
| 274 | `missing` = the rest |
| 276-283 | embed only those |
| 284 | merge new vectors into `known` |
| 291 | return vectors **in chunk order** |

[`reusable_vectors`](../../ai-service/src/ai_service/services/chunk_save.py#L115-L138) matches by text hash, tenant, document and model. [`text_hash`](../../ai-service/src/ai_service/services/chunk_save.py#L66-L69) is SHA-256 of the embedded text.

### `embed_passages` ([embedding.py:203-245](../../ai-service/src/ai_service/services/embedding.py#L203-L245))

| Lines | Meaning |
|---|---|
| 214-217 | need a key; no empty text |
| 219 | remove duplicates, keep order |
| 220 | estimate tokens (+11 per text) |
| 223 | split into batches |
| 225-232 | send each batch |
| 233-236 | store results and totals |
| 237-245 | one vector per input, duplicates included |

All or nothing: it raises instead of returning a list with holes.

| Function | What it does |
|---|---|
| [`make_batches`](../../ai-service/src/ai_service/services/embedding.py#L103-L116) | groups by maximum texts **and** tokens |
| [`_send`](../../ai-service/src/ai_service/services/embedding.py#L147-L200) | up to 4 attempts; waits for the Pacer; 429, 5xx and network errors are retried; other 4xx fail at once |
| [`Pacer.wait_for`](../../ai-service/src/ai_service/services/embedding.py#L84-L100) | sliding 60 s limit on tokens and requests |
| [`_retry_after`](../../ai-service/src/ai_service/services/embedding.py#L119-L124) | reads the server's `retry-after` header |
| [`_read_answer`](../../ai-service/src/ai_service/services/embedding.py#L127-L144) | checks order, size 1,024, real numbers, not all zero |

Pauses are about 5, 10 and 20 s with random jitter, at most 60 s.

---

## 10. Save (the "upsert" stage)

### `save_chunks` ([chunk_save.py:162-243](../../ai-service/src/ai_service/services/chunk_save.py#L162-L243))

1. One vector per chunk, else error.
2. `_owned_document(lock=True)`: the document row is locked.
3. Compute an id for every new chunk.
4. Read the old rows.
5. Delete old ids that are not in the new set.
6. Insert ids that did not exist.
7. For ids that exist, write only fields that differ.
8. Update the document: title, cleaned text, file hash, ingestion record.
9. `flush`; **the caller commits**.

| Helper | What it does |
|---|---|
| [`_owned_document`](../../ai-service/src/ai_service/services/chunk_save.py#L76-L85) | the document, only for this tenant; optional row lock |
| [`chunk_id`](../../ai-service/src/ai_service/services/chunk_save.py#L72-L73) | `uuid5(document, version, position, text hash)`: the same input gives the same id |
| [`_metadata`](../../ai-service/src/ai_service/services/chunk_save.py#L148-L159) | title, headings, header, tokens, pages, chunker, version |

### Job status helpers ([ingestion_jobs.py:70-139](../../ai-service/src/ai_service/services/ingestion_jobs.py#L70-L139))
`_change` updates a job **only from an allowed status**. `set_stage`, `succeed_job` and `fail_job` are built on it.

---

## 11. One example from start to end

You upload `notes.md`.

| Stage | What exists afterwards |
|---|---|
| API | document (empty text), file bytes, job `queued` |
| start | job `running`, attempt 1 |
| parse | one "page" of text |
| clean | front matter and comments removed |
| chunk | e.g. 6 chunks of at most 400 tokens |
| embed | 6 vectors of 1,024 numbers |
| upsert | 6 rows in `chunks`, job `succeeded` |

Upload the same file again: at "already done?" it stops with `up_to_date`. No embedding call, no cost.

(The 6 chunks are an illustration, not a real run.)

---

## 12. Known gaps

- A job that stays `queued` is never picked up again.
- A scanned page in a PDF disappears silently; there is no OCR.
- A table over 400 tokens is cut without its header row.
- A failed ingestion leaves an empty document.
- Ingestion does not write to Qdrant.
- The Pacer works for one worker only.

## 13. Say it in one minute

> "The API stores the file and a job and queues only the job id. The worker has a time limit and sorts errors into retryable and permanent. It skips unchanged documents using a file hash and a pipeline version, then parses, cleans and chunks in threads, embeds only new text through a rate limited client, and saves everything in one transaction with a row lock, after checking the file did not change."
