# Revision, Day 2: Pythonic features, typing, tooling and asyncio

15 questions with answers: **9 technical** (T) and **6 decision-based** (D). They come from my Day 2 code (`day-2/tasks/`, `day-2/docstore/`) and notes (`day-2/learning/`, `day-2/Notes/`).

## How I answer
| Kind | Shape of a good answer |
|---|---|
| **Technical** | 1. the direct answer in one sentence → 2. a tiny example → 3. the mistake it prevents |
| **Decision** | 1. what I chose → 2. why → 3. what it costs → 4. when I would choose differently |

**Looking up the code:** each question has a table of files and line numbers. Click a link, or open the file, press `Ctrl+G` and type the line number. Line numbers are as of 3 December 2026.

**For test practice:** read only the question, answer aloud in under a minute, then compare. Mark each one: ✅ knew it, 🟡 partly, ❌ no.

**What is not done on Day 2:** task 6 (put `time.sleep(1)` inside the async fetcher and observe) and task 7 (tests with `pytest-asyncio` and `respx`). If asked, I say so, and answer from the concept (T8) and from what I would test (D1).

---

## Technical questions

### T1. What is the difference between an iterable, an iterator and a generator?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [1.iterable-vs-iterator.md:9](../day-2/learning/1.iterable-vs-iterator.md#L9) | "The two protocols" |
| [1.iterable-vs-iterator.md:55](../day-2/learning/1.iterable-vs-iterator.md#L55) | "iterators are used up" |
| [3.yield-and-yield-from.md:17](../day-2/learning/3.yield-and-yield-from.md#L17) | what `yield` does |
| [task5_fetcher.py:46](../day-2/tasks/task5_fetcher.py#L46) | a generator expression inside `dict.fromkeys` |

**Answer:** An **iterable** can give an iterator (`iter(x)`), like a list. An **iterator** gives the next item with `next()` and is used up after one pass. A **generator** is the easy way to write an iterator: a function with `yield` that pauses and continues.
```python
def count_to(n):
    for i in range(n):
        yield i

g = count_to(3)
list(g)   # [0, 1, 2]
list(g)   # []  already used up
```
**Why it matters:** generators are lazy, so large data does not have to be in memory at once.

### T2. How does a decorator with arguments work?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [task1_retry.py:25-44](../day-2/tasks/task1_retry.py#L25-L44) | level 1: `retry(...)` takes the settings and checks them |
| [task1_retry.py:45-75](../day-2/tasks/task1_retry.py#L45-L75) | level 2 `decorator(func)` and level 3 the wrappers |

**Answer:** There are three nested functions. `retry(times=3)` runs first and returns `decorator`; `decorator(func)` returns `wrapper`; `wrapper` runs on every call.
```python
@retry(times=3)
def call(): ...
# is the same as:  call = retry(times=3)(call)
```
**Detail to mention:** `times` is checked in level 1, so `retry(times=0)` fails immediately, when the function is defined, not at the first call.

### T3. Why do you use `functools.wraps`?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [task1_retry.py:48](../day-2/tasks/task1_retry.py#L48) | on the async wrapper |
| [task1_retry.py:61](../day-2/tasks/task1_retry.py#L61) | on the sync wrapper |
| [task1_retry.py:146-150](../day-2/tasks/task1_retry.py#L146-L150) | the test: name and docstring are kept |

**Answer:** A decorator replaces my function with the wrapper. Without `wraps`, the name and docstring become the wrapper's. `wraps` copies them over, which keeps logs, tracebacks and documentation correct.

### T4. How does a context manager work? What happens if the block raises?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [task2_timing.py:34-48](../day-2/tasks/task2_timing.py#L34-L48) | the `timer` class: `__enter__` and `__exit__` |
| [task2_timing.py:107-117](../day-2/tasks/task2_timing.py#L107-L117) | the test: the time is recorded and the error still comes out |

**Answer:** `with` calls `__enter__` at the start and `__exit__` at the end, **also when the block raises**. If `__exit__` returns `None` or `False`, the exception continues; if it returns `True`, the exception is swallowed.
**Follow-up:** *Another way to write one?* `@contextlib.contextmanager` with `try: yield ... finally:`.

### T5. What is the difference between `field_validator` and `model_validator`? What do `before` and `after` mean?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [task4_enquiry.py:74-79](../day-2/tasks/task4_enquiry.py#L74-L79) | `after` field validator: the value is already a `str` |
| [task4_enquiry.py:81-99](../day-2/tasks/task4_enquiry.py#L81-L99) | `before` validators for phone, course and budget |
| [task4_enquiry.py:101-105](../day-2/tasks/task4_enquiry.py#L101-L105) | model validator: a rule using two fields |

**Answer:** A field validator checks or cleans **one field**. A model validator sees the **whole model**, so it can compare fields. `before` runs on the raw input, before Pydantic's type check; `after` runs on the already typed value.
**Detail:** an `after` model validator does **not** run if a field already failed.

### T6. Threads, asyncio or processes? What is the GIL?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [task5_fetcher.py:92-95](../day-2/tasks/task5_fetcher.py#L92-L95) | the thread version |
| [task5_fetcher.py:122-125](../day-2/tasks/task5_fetcher.py#L122-L125) | the asyncio version |
| [8.io-cpu-gil-concurrent-futures.md:17](../day-2/learning/8.io-cpu-gil-concurrent-futures.md#L17) | the GIL |
| [8.io-cpu-gil-concurrent-futures.md:97](../day-2/learning/8.io-cpu-gil-concurrent-futures.md#L97) | what I measured |

**Answer:** The **GIL** lets only one thread run Python code at a time in normal CPython. A thread waiting for the network releases it. So for **waiting** work use threads or asyncio; for **heavy calculation** use processes.

**My measurement (Python 3.14.2, 12 cores):**
| Work | Sequential | 8 threads | 4 processes |
|---|---|---|---|
| 8 waits of 0.5 s | 4.00 s | 0.51 s | not tried |
| 4 CPU tasks | 1.16 s | 1.11 s | 0.50 s |

**Mistake it prevents:** adding threads to speed up CPU work. Also: the GIL does not make `counter += 1` thread-safe.

### T7. What do `asyncio.gather` and `asyncio.Semaphore` do?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [task5_fetcher.py:103-112](../day-2/tasks/task5_fetcher.py#L103-L112) | `async with sem` and the in-flight counter |
| [task5_fetcher.py:122-125](../day-2/tasks/task5_fetcher.py#L122-L125) | the semaphore, the client and `gather` |
| [task5_fetcher.py:160-161](../day-2/tasks/task5_fetcher.py#L160-L161) | the check that the limit held |

**Answer:** `gather` runs many coroutines at the same time and returns their results **in the order given**. A semaphore limits how many may be inside a block at once. I start 121 tasks, but only 10 send a request at a time.
**JavaScript comparison:** `gather` is like `Promise.all`; Python has no built-in limit, so I add the semaphore.

### T8. What happens if you call `time.sleep` inside an `async` function?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [task1_retry.py:56-57](../day-2/tasks/task1_retry.py#L56-L57) | `await asyncio.sleep`, with the comment why |
| [task1_retry.py:176-184](../day-2/tasks/task1_retry.py#L176-L184) | the test: two waits overlap |
| [12.blocking-loop-to-thread-httpx.md:12](../day-2/learning/12.blocking-loop-to-thread-httpx.md#L12) | the measured freeze |
| [12.blocking-loop-to-thread-httpx.md:22](../day-2/learning/12.blocking-loop-to-thread-httpx.md#L22) | the fix, `to_thread` |

**Answer:** The event loop is **one thread**. `time.sleep` holds it, so every other task stops. I measured three 0.5 s jobs: with `time.sleep` inside `async def` they took **1.50 s** and a ticker task ran only once; with `await asyncio.to_thread(...)` **0.51 s**, and the ticker ran 9 times.
**Also say:** `to_thread` keeps the loop free but does not make CPU work faster.

### T9. What do `[**P, R]` and `Callable[P, R]` mean in your decorator?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [task2_timing.py:10](../day-2/tasks/task2_timing.py#L10) | `def timed[**P, R](func: Callable[P, R])` |
| [task2_timing.py:14](../day-2/tasks/task2_timing.py#L14) | `*args: P.args, **kwargs: P.kwargs` |
| [task2_timing.py:21](../day-2/tasks/task2_timing.py#L21) | the one `type: ignore`, on the async branch |

**Answer:** `P` stands for the **whole parameter list** of the decorated function and `R` for its return type. So the wrapper keeps the same signature, and the type checker still catches wrong arguments.
**Detail:** the `[**P, R]` syntax needs Python 3.12 or newer; older code writes `ParamSpec("P")`. Type hints are not checked when the program runs.

---

## Decision-based questions

### D1. Which failures do you retry in the fetcher, and why not all of them?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [task5_fetcher.py:55-61](../day-2/tasks/task5_fetcher.py#L55-L61) | 200 gives a record; 429 and 5xx raise; others return an error |
| [task5_fetcher.py:68](../day-2/tasks/task5_fetcher.py#L68) | what `@RETRY` retries |
| [task1_retry.py:53-55](../day-2/tasks/task1_retry.py#L53-L55) | only the listed exceptions are caught |

- **Choice:** retry network errors and timeouts (`httpx.TransportError`), **429** and **5xx**. Do not retry 404 or 403.
- **Why:** a retry helps only if the next try can succeed. A page that does not exist will not appear.
- **Cost:** 3 attempts mean a failing page is slower, and the server gets more requests.
- **Limits I would name:** I ignore the server's `Retry-After` header; there is no total time limit; retrying a request that **changes** data could do it twice.
- **How I would test it (task 7, not done):** fake the server, return 429 then 200 and expect 2 calls; return 404 and expect 1.

### D2. Why exponential backoff with jitter and a maximum?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [task1_retry.py:10-15](../day-2/tasks/task1_retry.py#L10-L15) | the doubling delay with a cap |
| [task1_retry.py:18-22](../day-2/tasks/task1_retry.py#L18-L22) | "full jitter" |
| [task1_retry.py:132-144](../day-2/tasks/task1_retry.py#L132-L144) | the tests for both |

- **Choice:** wait up to 0.5, 1, 2, 4, 8 seconds, never more than 8; the real wait is random between 0 and that.
- **Why:** doubling gives a struggling server room; the cap stops very long waits; randomness stops many clients retrying at the same moment.
- **Cost:** the first wait can be almost 0, and timings are not predictable.
- **Design detail:** I kept `backoff_delay` separate from the random part, so the exact numbers can be tested.

### D3. Why is the semaphore inside the function that is retried, and only around the request?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [task5_fetcher.py:103-112](../day-2/tasks/task5_fetcher.py#L103-L112) | `@RETRY` outside, `async with sem` inside, status judged after |

- **Choice:** `@RETRY` wraps the whole function; the semaphore holds a slot only while the request runs.
- **Why:** while one page waits before a retry, its slot is **free** for another page.
- **If it were the other way round:** a few failing pages could hold all 10 slots while sleeping.
- **Cost:** a retried request must queue for a slot again.

### D4. How do you stop one bad page from killing the whole run?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [task5_fetcher.py:64-65](../day-2/tasks/task5_fetcher.py#L64-L65) | `failure`: an exception becomes a record |
| [task5_fetcher.py:78-82](../day-2/tasks/task5_fetcher.py#L78-L82) | the safe sync wrapper |
| [task5_fetcher.py:115-119](../day-2/tasks/task5_fetcher.py#L115-L119) | the safe async wrapper |
| [task5_fetcher.py:163-166](../day-2/tasks/task5_fetcher.py#L163-L166) | the check with a fake 404 page |

- **Choice:** each page catches its own errors after the retries and returns an error record.
- **Why:** without this, `gather` raises the first error and I lose the other results.
- **Alternative:** `TaskGroup` cancels the other tasks when one fails. That is right when the results are useless without all of them; here each page is independent.
- **Cost:** `except Exception` is broad: a programming bug would also become a "failed page". I print the failures so that I see them.
- **A weakness in my checks:** line 165 can hardly ever fail, because both sides count the same list. Line 164 is the check that matters.

### D5. In the enquiry model, why `extra="forbid"`, and why parse budget and phone in `before` mode?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [task4_enquiry.py:21-40](../day-2/tasks/task4_enquiry.py#L21-L40) | `parse_budget`: "5k", "₹25,000"; `bool` rejected |
| [task4_enquiry.py:43-60](../day-2/tasks/task4_enquiry.py#L43-L60) | `parse_phone` |
| [task4_enquiry.py:63-72](../day-2/tasks/task4_enquiry.py#L63-L72) | the model: `extra="forbid"`, limits with `Field` |
| [task4_enquiry.py:108-117](../day-2/tasks/task4_enquiry.py#L108-L117) | `process`: one bad row does not stop the others |

- **Choice:** unknown keys are errors; messy values are cleaned before the type check.
- **Why:** a silent extra key often means a typo or a wrong form. `"5k"` is not an integer, so it must be converted **before** Pydantic checks the type.
- **Detail that impresses:** `True` is an `int` in Python, so without the `bool` check a budget of `True` would become 1.
- **Cost:** `forbid` breaks callers who send additional fields. For a public API that may grow, I might use `ignore` and log it.
- **My test:** 30 rows, 12 valid and 18 invalid, each invalid one failing on the intended field.

### D6. Why did you turn `docstore` into a `uv` project with a `src/` layout and quality gates?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [pyproject.toml:12-13](../day-2/docstore/pyproject.toml#L12-L13) | the `docstore` command |
| [pyproject.toml:27-43](../day-2/docstore/pyproject.toml#L27-L43) | coverage minimum, strict mypy, ruff rules |
| [cli.py:28-35](../day-2/docstore/src/docstore/cli.py#L28-L35) | opening the store and reporting errors |
| [cli.py:38-55](../day-2/docstore/src/docstore/cli.py#L38-L55) | the `load` command |
| [conftest.py:25-31](../day-2/docstore/tests/conftest.py#L25-L31) | a fixture with an in-memory store |

- **Choice:** package in `src/docstore/`, its own lock file, tests with `pytest`, `mypy --strict`, `ruff`, coverage at least 85%.
- **Why:** with `src/`, tests import the **installed** package, as a user would. The lock file gives the same versions every time. The gates catch mistakes before I do.
- **Cost:** more setup and configuration for a small library.
- **Result I checked today:** 42 tests pass, coverage 100%.
- **Careful:** 100% coverage means every line ran, **not** that the behaviour is right. The duplicate-by-path weakness from Day 1 is still possible.

---

## Quick revision card
| Topic | One line to remember |
|---|---|
| Iterator | used up after one pass |
| Decorator with arguments | three levels |
| `wraps` | keeps name and docstring |
| `__exit__` returning `None` | the exception continues |
| Pydantic | `before` = raw input, `after` = typed value |
| GIL | threads help waiting, not calculating |
| `gather` | results in input order |
| `time.sleep` in async | freezes the whole loop |
| Retry | only what can succeed next time |
| Jitter | stops clients retrying together |
