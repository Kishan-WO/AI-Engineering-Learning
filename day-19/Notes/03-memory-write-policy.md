# My memory write policy (the day's note)

Written on 11 Dec 2026.

## What I asked
What should an assistant write into its memory, and what should it never keep?

## 1. Keep it
| Kind | Example | Category |
|---|---|---|
| who the user is | User is a MERN developer | `role` |
| how they like answers | User prefers short answers | `preference` |
| long-running work | User is learning AI engineering | `project` |
| another lasting fact | User is from Surat | `other` |

The test I use: **will this still help in a different conversation, weeks from now?**

## 2. Do not keep it
| What | Why |
|---|---|
| the question itself ("How do I add CORS?") | it matters only now |
| greetings, thanks, moods | nothing to use later |
| facts about the world or other people | the memory is about this user |
| passwords, keys, phone numbers, emails, ID and bank numbers | a leak would hurt |
| health, religion, politics | sensitive, and no feature of mine needs it |
| anything taken from a document or an answer | a document could plant a false "fact" |

## 3. One fact, one truth
- A changed fact **replaces** the old one. Both are never current at once.
- When unsure, save nothing.

## 4. The user stays in control
- every query filters on the tenant **and** the user
- I can list my facts and delete any of them
- deleting a fact also deletes its older versions
- memory can be switched off with `MEMORY_ENABLED=false`

## 5. What my code enforces, and what only the prompt asks
| Rule | Prompt | Code |
|---|---|---|
| no emails, long numbers, passwords, keys | yes | **yes** |
| only the user's own message | | **yes** |
| at most 5 facts per message, 200 characters each | | **yes** |
| no health, religion or politics | yes | no |
| only lasting facts | yes | no |

A rule that lives only in the prompt can be broken by the model.

## 6. What is missing
- The user is not asked before something is saved. Memory is on by default.
- There is no way to edit a fact, only to delete it or to say something new in chat.

## Quick check
1. What one question decides whether something is worth remembering?
2. Which rules would still hold if the model ignored the prompt?
3. Why is a fact from a document dangerous?
4. What can the user do about a wrong memory?
