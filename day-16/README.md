# Day 16: Tool calling

**Build target (from the plan):** a tool-calling loop with three tools, validation and error recovery.

These are the learning notes, written **before** the build. The plan's work blocks: learn 2.5 h, build 5 h (tool registry, loop, three tools, failure drills), notes 0.5 h (a tool-design checklist).

## Layout
```
day-16/
  README.md      this index
  learning/      the concept notes
```

## Learning notes (`learning/`)
| Note | Plan block | What it covers |
|---|---|---|
| `1.the-tool-calling-loop.md` | The loop | the steps, the security boundary, message shapes and matching ids |
| `2.tool-design.md` | Tool design | names, descriptions, schemas from typed functions, small results, safe tools |
| `3.tool-choice-and-parallel-calls.md` | Tool-choice control | `auto`, required, one named tool, none; running calls together; measuring selection |
| `4.errors-validation-and-security.md` | Error feedback and validation | Pydantic checks, readable errors, timeouts, maximum rounds, dangerous arguments |

## Notes (`Notes/`)
| Note | Goes with | What it covers |
|---|---|---|
| `01-arguments-the-model-must-never-choose.md` | `learning/2`, section 4 | trusted context from the login, how my registry does it, a real refused call, and arguments that are still dangerous |
| `02-tool-design-quick-check.md` | `learning/2` | answers to its four quick-check questions |
| `03-tool-choice.md` | `learning/3`, section 1 | what the four `tool_choice` settings mean, and which ones my code uses |
| `04-how-to-make-a-decorator.md` | `learning/2`, section 3 | decorators step by step with real output, and my registry's `tool` method line by line |
| `05-openai-tool-message-functions.md` | `learning/1`, sections 4 to 6 | which of the four translation functions runs when, through two rounds of one question |
| `06-chat-tool-loop.md` | `learning/1` | how the tool loop of `/chat` works, what stops it, failures, and what it does not do yet |

## Tasks (from the plan, not started)
| Task | What |
|---|---|
| **1** | A tool registry: a decorator that turns a typed Python function into a tool schema (made by Pydantic), with argument validation |
| **2** | Tools: `search_docs` (my RAG retrieval), `get_current_time` (IST aware) and one real external API |
| **3** | A tool-calling loop for `/chat` with a maximum number of rounds, running parallel calls in parallel |
| **4** | Log every decision: which tool, arguments, result size, latency |
| **5** | 20 test prompts where the correct tool is known; measure selection accuracy; improve the descriptions and measure again |
| **6** | Break a tool: the external API times out and returns bad data; the model must recover or say so clearly |
| **7** | Try to make the model call a tool with dangerous arguments (such as a path traversal in a file tool); prove that validation blocks it |
| Notes | A tool-design checklist |

## Where my project stands (read from the code on 4 Dec 2026)
| Item | State | What it means for today |
|---|---|---|
| `ChatMessage` | a role (`system`, `user`, `assistant`) and text | no way yet to hold a tool call or a tool result |
| `LLMRequest` | messages, `max_tokens`, `cache_system`, context | no list of tools, no `tool_choice` |
| `LLMResponse` | text, stop reason, usage | no tool calls come back |
| OpenAI-style adapter (Gemini) | text and structured output | tool calling must be added |
| Anthropic adapter | uses a forced tool only for structured output | the idea is there, a real loop is not |
| `/chat` | streams text | the loop has to live with streaming |
| `search_docs` | `find_chunks` already searches one tenant | the tool is mostly a wrapper |
| `get_current_time` | `ZoneInfo("Asia/Kolkata")` **fails** on my Windows PC: `No time zone found with key Asia/Kolkata` | the `tzdata` package is not installed; see note 2 |

## Points to settle at the start of the build
- **Which external API?** Weather or currency. Check its terms, whether it needs a key, and its limits before choosing.
- **Streaming and tools together.** The simplest first version runs the tool rounds without streaming and streams only the final answer. Or stream everything and collect the tool calls from the pieces.
- **Where the loop lives:** a service of its own that `/chat` calls, so it can be tested with a fake model.
- **What gets stored** in the conversation: only the final answer, or the tool calls and results too.
- **Does my model support parallel calls and `tool_choice` the way I expect?** To check with a real request, not assumed.
- **Cost:** each round is one more model call that sends the whole history again.

## What earlier days already give me
- **Decorators** (Day 2), for the registry.
- **Pydantic schemas and a repair loop** (Day 5), for arguments.
- **Retries, fallback, limits and cost per call** (Day 6).
- **A prompt registry** (Day 7) and **routing and parallel calls with limits** (Day 8).
- **SSRF protection** (Day 11), if a tool ever takes a link.
- **Tenant-isolated retrieval** (Days 10 to 14).
- **Tracing** (Day 15): each tool call can be a span.
