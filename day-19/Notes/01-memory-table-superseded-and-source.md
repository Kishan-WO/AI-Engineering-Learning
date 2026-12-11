# The memory table: `superseded_by` and `source_message_id`

Written on 10 Dec 2026. File: `ai-service/src/ai_service/db/models/memory.py` (task 1).

## What I asked
What are the columns `superseded_by` and `source_message_id` for?

## 1. In short
Both are **links to another row**, like an `ObjectId` reference in Mongoose.

| Column | Points to | Answers |
|---|---|---|
| `source_message_id` | a row in `messages` | **Where** did the assistant learn this? |
| `superseded_by` | another row in `memories` | **What replaced** this? |

## 2. `source_message_id`: where the fact came from
I type in chat:
```text
message 42:  "I am a MERN developer"
```
The memory remembers which message it came from:

| id | fact | source_message_id |
|---|---|---|
| A | user is a MERN developer | 42 |

So if I ask "why does it think that about me?", I can open message 42.

```python
source_message_id: Mapped[int | None] = mapped_column(   # a number, or empty
    BigInteger().with_variant(Integer, "sqlite"),        # same type as messages.id
    ForeignKey("messages.id", ondelete="SET NULL"),      # must be a real message
    nullable=True,                                       # allowed to be empty
)
```

`ondelete="SET NULL"`: if I delete that chat, the memory **stays** and only this column becomes empty.

```text
before:  A  "user is a MERN developer"   source = 42
         (I delete the chat)
after:   A  "user is a MERN developer"   source = empty
```

## 3. `superseded_by`: what replaced the fact
"Superseded" means replaced by a newer one.

Monday, "I prefer JavaScript":

| id | fact | superseded_by |
|---|---|---|
| A | prefers JavaScript | *empty* |

Friday, "I prefer Python now". Row A is **not edited**. Row B is added, and A points to it:

| id | fact | superseded_by |
|---|---|---|
| A | prefers JavaScript | **B** (old) |
| B | prefers Python | *empty* (current) |

So one rule finds what is true today:
```python
select(Memory).where(Memory.superseded_by.is_(None))    # rows nothing has replaced
```
In MongoDB: `Memory.find({ supersededBy: null })`.

Why not overwrite the row? The history would be lost, and I could not check that the change happened correctly (task 5).

```python
superseded_by: Mapped[uuid.UUID | None] = mapped_column(   # the id of the newer memory
    ForeignKey("memories.id", ondelete="CASCADE"),         # points to the SAME table
    nullable=True,                                         # empty = still current
    index=True,                                            # makes lookups fast
)
```

`ondelete="CASCADE"`: if I delete the new fact (B), the old one (A) is deleted too. Without this, deleting "prefers Python" would make "prefers JavaScript" look current again.

## 4. The two delete rules side by side
| I delete | What happens | Reason |
|---|---|---|
| the chat message | the memory stays (`SET NULL`) | the fact is still true |
| the newer memory | its older versions go too (`CASCADE`) | old facts must not come back |

## 5. Checked
Before pasting the code, both rules were tried on a throwaway PostgreSQL database:

| Check | Result |
|---|---|
| after "uses Python" replaced "uses Node" | only "uses Python" is current |
| after deleting the chat | 2 memories left, 0 with a source |
| after deleting "uses Python" | 0 memories left |

## Quick check
1. Which column tells me whether a memory is still current?
2. What happens to a memory when its chat is deleted?
3. Why add a new row instead of editing the old fact?
4. What would go wrong if `superseded_by` used `SET NULL`?
