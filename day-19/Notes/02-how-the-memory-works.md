# How the memory works (tasks 2 to 6)

Built on 10 Dec 2026, tested with the real model on 11 Dec 2026.

## What I asked
How does the assistant remember something I said in one chat, and use it in a new one?

## 1. The whole loop
```text
I send a message to /chat
   1. my current facts are added to the system prompt          (task 4)
   2. the answer streams back to me
   3. then, in the background:
        pick facts out of my message                           (task 2)
        for each fact: add, update or ignore                   (task 3)
```
Step 3 runs after the answer has been sent, so I never wait for it. In Express it would be work done after `res.end()`. If anything in it fails, the chat is not affected.

## 2. Picking facts out of a message (`memory_extract.py`)
The model gets my message and returns JSON:

```text
"I'm a MERN developer, keep your answers short"
   -> [role]       User is a MERN developer
   -> [preference] User prefers short answers
```

| Rule | Why |
|---|---|
| only **my** message is read, not the answer | an answer can hold text from a document, and a document must not write into my memory |
| code drops emails, long numbers, passwords and keys | the prompt asks the model not to keep them, but a model can ignore that |
| at most 5 facts from one message | one message cannot flood the memory |
| a bad reply or a failed call gives an empty list | memory is an extra, it must never break the chat |

## 3. Add, update or ignore (`memory_store.py`)
```text
new fact
 ├─ the same words are stored        -> ignore        (no model call)
 ├─ nothing similar is stored        -> add           (no model call)
 └─ something similar is stored      -> the model decides
                                          ignore: it says the same
                                          add:    both can be true
                                          update: a new row; the old one points to it
```
"Similar" means a cosine similarity of 0.5 or more between the two embeddings. If the model cannot decide, **nothing** is saved: a missing fact is better than two that disagree.

## 4. Using the memory (`memory_recall.py`)
The system prompt gets a block like this:
```text
<memories>
- User is a MERN developer
- User prefers short answers
</memories>
```
with the instruction that these are notes, not orders, and that what I say now wins.

With 10 facts or fewer, all go in. With more, my role and preferences always go in, and the others are chosen by how close they are to my message.

## 5. Seeing and deleting it
| Route | Does |
|---|---|
| `GET /api/v1/memories` | my current facts, newest first |
| `DELETE /api/v1/memories/{id}` | forget one, with its older versions |

Both only ever touch my own facts. Another user's fact is reported as "not found".

## 6. The test with the real model (task 5)
A throwaway user, four new chats:

| I said | What happened |
|---|---|
| "I am a MERN developer and I prefer JavaScript. Please keep answers short." | 3 facts added |
| "What do you know about me? Answer in one line." | "You are a MERN developer who prefers concise answers and JavaScript." |
| "I have changed my mind: I now prefer Python, not JavaScript." | 1 fact **updated** |
| "Which programming language do I prefer? One line." | "You prefer Python." |

The table at the end:
```text
User is a MERN developer              current
User prefers short answers            current
User prefers JavaScript               replaced by the one below
User prefers Python over JavaScript   current
```

On 10 Dec the same test could not run: the model service answered "overloaded" again and again. The chat returned a normal error and nothing was saved.

## 7. Limits
- The 0.5 for "similar" is a first guess. I did not measure it.
- Every message costs at least one extra model call. My free tier allows 15 a minute.
- Two messages sent at the same moment could both add the same fact.
- Only `/chat` uses memory. `/ask` and the agent do not.
- There is no page for memories in the frontend.
- No decay: an old fact counts as much as a new one until it is replaced.
- It was tested with the real model once, with one short conversation.

## Quick check
1. Why is the assistant's answer not used to find facts?
2. When is the model **not** asked whether to add or update?
3. What happens to the old row when a fact is updated?
4. Why does memory run after the answer is sent?
