# Revision, Day 1: Python core for a JavaScript developer

15 questions with answers: **9 technical** (T) and **6 decision-based** (D). All of them come from my Day 1 code (`day-1/tasks/`) and notes (`day-1/Notes/`, `day-1/learning/`).

## How I answer
| Kind | Shape of a good answer |
|---|---|
| **Technical** | 1. the direct answer in one sentence → 2. a tiny example → 3. the mistake it prevents |
| **Decision** | 1. what I chose → 2. why → 3. what it costs → 4. when I would choose differently |

**Looking up the code:** each question has a table of files and line numbers. Click a link, or open the file and press `Ctrl+G` and type the line number. Links into `ai-service` work on my PC (the two repositories sit side by side), not on GitHub. Line numbers are as of 3 December 2026; if the code changes, search for the function name.

**For test practice:** read only the question, answer aloud in under a minute, then compare. Mark each one: ✅ knew it, 🟡 partly, ❌ no.

---

## Technical questions

### T1. What is a mutable default argument, and why is it a bug?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [task4_bugs.py:19-23](../day-1/tasks/task4_bugs.py#L19-L23) | `add_tag_buggy`: the bug |
| [task4_bugs.py:25-31](../day-1/tasks/task4_bugs.py#L25-L31) | `add_tag_fixed`: the `None` pattern |
| [task4_bugs.py:33-69](../day-1/tasks/task4_bugs.py#L33-L69) | `demo_mutable_default`: proves both with asserts |

**Answer:** A default value is created **once, when the `def` statement runs**, not on each call. So a default list or dict is one object shared by every call that does not pass its own.
```python
def add(tag, tags=[]):
    tags.append(tag)
    return tags

add("a")   # ['a']
add("b")   # ['a', 'b']
```
The fix is the `None` pattern:
```python
def add(tag, tags=None):
    if tags is None:
        tags = []          # a new list on every call
    tags.append(tag)
    return tags
```
**Say also:** JavaScript creates the default again on every call, so this surprises JS developers.
**Follow-up:** *Why `if tags is None` and not `if not tags`?* An empty list passed by the caller is "falsy", so `if not tags` would silently replace their list.

### T2. What is the difference between a shallow copy and a deep copy?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [task4_bugs.py:88-126](../day-1/tasks/task4_bugs.py#L88-L126) | `demo_shallow_copy`: shallow leaks, deep does not |
| [task4_bugs.py:128-137](../day-1/tasks/task4_bugs.py#L128-L137) | the `[[0]*3]*3` trap and its fix |
| [task1_exercises.py:136-148](../day-1/tasks/task1_exercises.py#L136-L148) | `merge_settings_v1` / `v2`: shallow merges |

**Answer:** A shallow copy makes a new outer container but keeps the **same** inner objects. A deep copy also copies everything nested.
```python
import copy
defaults = {"llm": {"temperature": 0.0}}
a = defaults.copy()
a["llm"]["temperature"] = 0.9      # defaults changes too
b = copy.deepcopy(defaults)        # independent
```
`.copy()`, `{**d}`, `list(x)` and `x[:]` are all shallow. The same trap: `[[0] * 3] * 3` is **one** inner list three times; write `[[0] * 3 for _ in range(3)]`.

### T3. What is the difference between `==` and `is`?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [store.py:31-32](../day-1/tasks/docstore/store.py#L31-L32) | `if doc is None` in `DocumentStore.get` |
| [store.py:40-41](../day-1/tasks/docstore/store.py#L40-L41) | the same check in `delete` |
| [task4_bugs.py:27-28](../day-1/tasks/task4_bugs.py#L27-L28) | `if tags is None` |

**Answer:** `==` asks "are the values equal?" and a class can define it. `is` asks "is it the very same object?". For `None` I use `is None`.
**Mistake it prevents:** `if x == None` can be changed by a class's own `__eq__`. And `if not x` is different from `if x is None`, because `0`, `""` and `[]` are also falsy.

### T4. Which values are falsy in Python, and how is that different from JavaScript?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [task2_chunk_words.py:9-10](../day-1/tasks/task2_chunk_words.py#L9-L10) | `if not chars`: an empty list is falsy |
| [storage.py:75-76](../day-1/tasks/docstore/storage.py#L75-L76) | `if not content.strip()`: an empty string is falsy |

**Answer:** `None`, `False`, `0`, `""`, and **empty containers** `[]`, `{}`, `set()`, `()`. In JavaScript `[]` and `{}` are truthy.
```python
[] or "default"      # 'default'
```
**Mistake it prevents:** `name = user_name or "anon"` replaces a real `""` or `0`. Python has no `??`, so I write `x if x is not None else default`.

### T5. What do `*args` and `**kwargs` mean? And a lone `*` in a signature?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [auth_service.py:25](../../ai-service/src/ai_service/services/auth_service.py#L25) | `register(session, *, email, password, tenant_name)` (in `ai-service`, not in the Day 1 code) |
| [task1_exercises.py:143-148](../day-1/tasks/task1_exercises.py#L143-L148) | `{**defaults, **overrides}`: unpacking two dicts |

**Answer:** In a **definition** they collect: `*args` takes extra positional arguments into a tuple, `**kwargs` extra keyword arguments into a dict. In a **call** they unpack: `f(*my_list, **my_dict)`.
A lone `*` means everything after it **must be passed by name**:
```python
def register(session, *, email, password): ...
register(s, email="a@x.com", password="p")   # ok
register(s, "a@x.com", "p")                  # TypeError
```

### T6. What does `@dataclass` give you? What do `default_factory` and `kw_only=True` do?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [models.py:8-19](../day-1/tasks/docstore/models.py#L8-L19) | the `Document` dataclass: `kw_only`, `default_factory` |

**Answer:** `@dataclass` writes `__init__`, `__repr__` and `__eq__` from the typed fields.
- `default_factory=list` builds a **new** value for each object. A plain `tags: list[str] = []` is refused with a `ValueError`, because it would be the shared-list bug.
- `kw_only=True` makes callers pass fields by name, and lets a field with a default (`id`) stand before fields without one.

**My code:** `docstore/models.py`: `id`, `tags` and `created_at` all use `default_factory`.

### T7. What are dunder methods? Give examples from your code.

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [store.py:53-54](../day-1/tasks/docstore/store.py#L53-L54) | `__len__` |
| [store.py:56-57](../day-1/tasks/docstore/store.py#L56-L57) | `__iter__` |
| [store.py:59-61](../day-1/tasks/docstore/store.py#L59-L61) | `__contains__` |

**Answer:** Methods with double underscores that connect my class to Python's built-in syntax. In `DocumentStore`: `__len__` makes `len(store)` work, `__iter__` makes `for doc in store` work, and `__contains__` makes `doc_id in store` work.
**Detail to mention:** my `__contains__` accepts any object and returns `False` for non-strings, because `in` can be given anything.

### T8. What is an abstract base class, and how do you write one?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [storage.py:14-31](../day-1/tasks/docstore/storage.py#L14-L31) | `Storage`, the abstract base class |
| [storage.py:34-50](../day-1/tasks/docstore/storage.py#L34-L50) | `InMemoryStorage`, one implementation |
| [storage.py:53-57](../day-1/tasks/docstore/storage.py#L53-L57) | `JsonStorage`, the other |

**Answer:** A class that lists methods its subclasses **must** implement, and that cannot be created itself.
```python
from abc import ABC, abstractmethod

class Storage(ABC):
    @abstractmethod
    def put(self, doc): ...
```
If a subclass misses a method, creating it raises `TypeError`. In TypeScript this is close to an `abstract class`. Python's other option is `typing.Protocol`, which checks the shape without inheritance.

### T9. How does Python's `%` differ from JavaScript's, and what do `/` and `//` return?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [task1_exercises.py:157-165](../day-1/tasks/task1_exercises.py#L157-L165) | `rotate`: `k %= len(items)` (line 164) |

**Answer:** Python's `%` takes the sign of the **divisor**: `(-2) % 5` is `3`; JavaScript gives `-2`. `/` always returns a float (`7 / 2` is `3.5`); `//` is floor division (`7 // 2` is `3`).

---

## Decision-based questions

### D1. In `chunk_words`, why is `overlap >= size` an error instead of something you fix silently?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [task2_chunk_words.py:2-7](../day-1/tasks/task2_chunk_words.py#L2-L7) | the three argument checks |
| [task2_chunk_words.py:9-10](../day-1/tasks/task2_chunk_words.py#L9-L10) | the empty-text return comes **after** the checks |
| [task2_chunk_words.py:12](../day-1/tasks/task2_chunk_words.py#L12) | the step `size - overlap` |

- **Choice:** raise `ValueError`.
- **Why:** the window moves by `size - overlap`. If that is 0 or negative, the window never moves forward. It is a caller's mistake, and hiding it would give strange results later.
- **Cost:** the caller must handle the error.
- **Also say:** I check the arguments **before** returning `[]` for empty text. My first version did it the other way round, so `chunk_words("", 0, 0)` silently returned `[]`.

### D2. How did you find the off-by-one bug in `chunk_words`, and how would you prevent it?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [task2_chunk_words.py:12-16](../day-1/tasks/task2_chunk_words.py#L12-L16) | the loop; the fixed stop test is on lines 15-16 |
| [task2_chunk_words.py:19-41](../day-1/tasks/task2_chunk_words.py#L19-L41) | the boundary tests |
| [task2_chunk_words.py:43-57](../day-1/tasks/task2_chunk_words.py#L43-L57) | invalid arguments, with failures collected |

- **What happened:** when a chunk ended exactly at the end of the text, the loop made one extra chunk that only repeated words.
- **Fix:** stop when `i + size >= len(words)`; I had `>`.
- **Prevention:** test the **boundaries**: exact fit, one word too short, one too long, empty text, text shorter than the window.
- **Improvement I would name:** with `pytest` and `parametrize`, each case is reported on its own. A plain `assert` stops the script at the first failure.

### D3. Why does `DocumentStore` receive a storage object instead of inheriting from one?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [store.py:13-14](../day-1/tasks/docstore/store.py#L13-L14) | the store receives a `Storage` |
| [store.py:16-23](../day-1/tasks/docstore/store.py#L16-L23) | `add` uses only the interface |
| [storage.py:14-31](../day-1/tasks/docstore/storage.py#L14-L31) | the four methods a backend must have |

- **Choice:** composition: the store **has a** storage.
- **Why:** the same store works with `InMemoryStorage()` or `JsonStorage("docs.json")`. Tests use memory and are fast; the real run uses a file. A new backend (a database) needs only the four methods `put`, `get`, `delete`, `all`.
- **Cost:** one more object to create and pass in.
- **When inheritance fits:** when the child really **is a** kind of the parent and shares its behaviour.

### D4. Why did you write your own exception classes with one base class?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [exceptions.py:4-17](../day-1/tasks/docstore/exceptions.py#L4-L17) | the exception classes |
| [storage.py:78-79](../day-1/tasks/docstore/storage.py#L78-L79) | `raise StorageError(...) from e` |
| [storage.py:107-109](../day-1/tasks/docstore/storage.py#L107-L109) | `JsonStorage.get` returns `None` |
| [store.py:25-33](../day-1/tasks/docstore/store.py#L25-L33) | `DocumentStore.get` raises |

- **Choice:** `DocStoreError` with `DocumentNotFoundError`, `DuplicateDocumentError` and `StorageError` under it.
- **Why:** a caller can catch **one** class for anything from my library, or a specific one to react differently. A built-in `KeyError` would not say where it came from.
- **Detail:** when I convert a low-level error I write `raise StorageError(...) from e`, so the original cause stays visible.
- **Related choice:** `Storage.get` returns `None` for a missing id, but `DocumentStore.get` **raises**. The low layer reports a fact; the public layer decides it is an error.

### D5. How does `JsonStorage` save safely, and what is still wrong with this design?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [storage.py:90-100](../day-1/tasks/docstore/storage.py#L90-L100) | `_save`: temp file, then `replace` |
| [storage.py:70-88](../day-1/tasks/docstore/storage.py#L70-L88) | `_load` reads the whole file |
| [storage.py:102-105](../day-1/tasks/docstore/storage.py#L102-L105) | `put` = load, change, save |
| [store.py:53-54](../day-1/tasks/docstore/store.py#L53-L54) | `__len__` loads everything |

- **Choice:** write a temporary file, then `replace` the real file with it.
- **Why:** a crash in the middle never leaves half a JSON file.
- **What it does not solve:**
  1. **Speed:** every `put` reads the whole file and writes it all again. Loading 50 files rewrites the file 50 times, and each time it is bigger.
  2. **Two writers at once:** both read the same old content, and the second save drops the first one's document.
  3. `len(store)` loads and parses the whole file.
- **When I would change it:** more than a few hundred documents, or more than one process: use SQLite or PostgreSQL. The `Storage` interface lets me swap it without changing `DocumentStore`.

### D6. Why can `load_folder` be run twice without duplicates, and when would that fail?

**Look here in my code:**

| File and lines | What to look at |
|---|---|
| [loader.py:37](../day-1/tasks/docstore/loader.py#L37-L37) | `existing_sources` |
| [loader.py:48-49](../day-1/tasks/docstore/loader.py#L48-L49) | skip a file already stored |
| [loader.py:52-55](../day-1/tasks/docstore/loader.py#L52-L55) | skip a file that is not UTF-8 |
| [document_service.py:81-82](../../ai-service/src/ai_service/services/document_service.py#L81-L82) | `ai-service`: a content hash instead of a path |

- **Choice:** it collects the `source` (file path) of every stored document and skips files already there. A file that is not valid UTF-8 is skipped with a warning, so one bad file does not stop the run.
- **Why not compare ids:** each new `Document` gets a random id, so ids can never match.
- **When it fails:** the check is on the **path text**. I checked it: loading `data/sample_docs` adds 50, loading it again adds 0, but loading the **same folder by its absolute path adds all 50 again**. Also, a file whose **content changed** is skipped and stays old.
- **Better:** store a resolved path and a hash of the content (which `ai-service` does later with `content_hash`).

---

## Quick revision card
| Topic | One line to remember |
|---|---|
| Default arguments | evaluated once, at `def` time |
| Copies | `.copy()` is shallow; `deepcopy` for nested data |
| `None` | compare with `is` |
| Falsy | includes empty `[]`, `{}`, `set()` |
| `*` alone | arguments after it must be named |
| Dataclass | `default_factory` for lists, dicts, ids, times |
| ABC | missing method means the class cannot be created |
| Errors | one base class; `raise ... from e` |
| Composition | "has a" is easier to swap than "is a" |
| Safe file write | temp file, then replace |
