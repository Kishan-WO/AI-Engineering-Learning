# MCP resources and prompts

Goes with `learning/1.architecture-and-primitives.md`, section 5.

## 1. The three primitives: who decides?
| Primitive | What it is | Who decides to use it | Like |
|---|---|---|---|
| tool | an action | the **model** | a function the model calls |
| **resource** | readable content with an address | the **application or user** | a file you attach |
| **prompt** | a ready-made request | the **user** picks it | a slash command or a template button |

## 2. Resource
A resource is content identified by a **URI**. Mine:
```text
docs://{doc_id}          a template: {doc_id} is filled in
docs://3f2a...           one real resource
```
The client finds templates with `resources/templates/list` and reads one with `resources/read`.

### My code
```python
@server.resource("docs://{doc_id}", mime_type="text/plain")
async def document_resource(doc_id: str) -> str:
    """The text of one of the organisation's documents, by its id."""
    try:
        title, text = await read_document(get_context(), uuid.UUID(doc_id))
    except ValueError, DocumentNotFoundError:
        raise ResourceNotFoundError("document not found") from None
    ...
    return f"{title}\n\n{text}"
```
| Point | Why |
|---|---|
| `{doc_id}` in the URI matches the parameter name | the library passes that part of the URI in |
| `uuid.UUID(doc_id)` | refuses anything that is not an id |
| bad id, missing and **another tenant's** all give "document not found" | nobody can find out which ids exist |
| text over 8,000 characters is cut and says so | the reader knows something is missing |
| `read_document` is shared with the `get_document` tool | one tenant filter and one timeout |

A missing resource is a **protocol error** (`-32602`), not an empty answer.

### Resource or tool?
`get_document` and `docs://{doc_id}` return the same text. The difference is who asks:
```text
tool     : the model decides "I need that document"
resource : the user or app says "put this document into the context"
```

**One limit of mine:** I offer a template only, no list of documents. A client must already know an id, for example from `search_docs`.

## 3. Prompt
A prompt is a **template the server offers**, with arguments. It does not call a model and does not search. It only returns messages.

The client finds them with `prompts/list` and gets one with `prompts/get`.

### My code
```python
@server.prompt()
def summarise_topic(topic: Annotated[str, Field(min_length=2, max_length=200, ...)]) -> str:
    """Summarise what the organisation's documents say about one topic."""
    return (
        "Summarise what my organisation's documents say about the topic below. Use the "
        "search_docs tool first, and get_document if a passage is not enough. Use only what "
        "they say, cite the document titles, and say so if they say nothing.\n\n"
        f"<topic>\n{topic.replace('<', '&lt;')}\n</topic>"
    )
```
The function's name is the prompt's name, and the docstring is its description.

### What happens
```text
user picks "summarise_topic", types "CORS"
  -> client asks the server for the prompt   (prompts/get)
  -> server returns the text with <topic>CORS</topic>
  -> the client sends that text to ITS model
  -> the model calls search_docs, then answers
```

| Point | Why |
|---|---|
| the topic is inside `<topic>` tags | the model sees where the user's words begin and end |
| `<` is replaced by `&lt;` | a topic cannot close the tag and add its own instructions |
| it tells the model to use only the documents and cite them | the same grounding as `/ask` (Day 12) |

The wording is a request, not a guarantee: the other app's model may not follow it.

## 4. What I checked
- Tests: the resource returns title and text; another tenant's id and a non-id are "document not found" with none of the content; the prompt is listed and a `</topic>` inside the topic is escaped.
- Over stdio: the template and the prompt are listed, and the prompt text ends with my topic in its tags.
- **Not checked:** reading a real document from my database through the resource, and what a real client's model does with the prompt.

Code: [server.py, lines 101-126](../../../ai-service/src/ai_service/mcp_server/server.py#L101-L126) (resource and prompt), [line 38](../../../ai-service/src/ai_service/mcp_server/server.py#L38) (`read_document`). The file is on the `day-17` branch.

## Quick check
- Who decides to use a tool, a resource and a prompt?
- Why do a missing document and another tenant's document give the same answer?
- Does `prompts/get` call a model?
- What does replacing `<` in the topic prevent?
