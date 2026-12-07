# How to make a decorator, and the `tool` decorator of my registry

Goes with `learning/2.tool-design.md`, section 3. The basics are also in `day-2/learning/4.decorators.md`.

## What I asked
How to make a decorator, and to explain the `tool` method of `ToolRegistry`.

## 1. What a decorator is
A function that **takes a function** and gives back a function. `@name` above a function is only a short way of writing:

```python
@log_call
def add(a, b): ...

# is the same as
def add(a, b): ...
add = log_call(add)
```
In JavaScript terms it is a higher-order function: `const add2 = logCall(add)`.

Functions are values, so they can be passed, returned and defined inside other functions.

## 2. Step 1: the simplest kind, which wraps
```python
def log_call(func):
    def wrapper(*args):
        print("calling", func.__name__)
        return func(*args)
    return wrapper

@log_call
def add(a, b):
    return a + b

print(add(2, 3))
print("name after wrapping:", add.__name__)
```
Output I got:
```text
calling add
5
name after wrapping: wrapper
```
The name became `wrapper`. `@functools.wraps(func)` on the inner function keeps the real name and docstring.

## 3. Step 2: a decorator with settings
`@tool(timeout=5)` has brackets, so there is **one more layer**:

```text
tool(timeout=5)       -> returns register        (takes the settings)
register(get_time)    -> returns the function    (takes the function)
```

```python
tools = {}

def tool(timeout=10.0):
    print("1. tool() runs, timeout =", timeout)
    def register(func):
        print("2. register() runs for", func.__name__)
        if func.__name__ in tools:
            raise ValueError(f"duplicate tool: {func.__name__}")
        tools[func.__name__] = (func, timeout)
        return func                      # the same function, not wrapped
    return register

@tool(timeout=5)
def get_time():
    return "10:00"

print("3. module loaded; registered:", list(tools))
print("4. calling:", get_time())
```
Output I got:
```text
1. tool() runs, timeout = 5
2. register() runs for get_time
3. module loaded; registered: ['get_time']
4. calling: 10:00
```
**Lines 1 and 2 happen when the file is loaded**, before anyone calls `get_time`.

Registering a second `get_time` gave `duplicate tool: get_time`.

## 4. My real code, line by line

```python
def tool[F: Callable[..., Any]](
    self, timeout: float = 10.0, loggable: tuple[str, ...] = ()
) -> Callable[[F], F]:
```
| Part | Meaning |
|---|---|
| `[F: Callable[..., Any]]` | `F` is a type that means "some function". In TypeScript: `<F extends (...args: any[]) => any>` |
| `self` | the registry object (`this` in JavaScript) |
| `timeout` | seconds the tool may run; 10 by default |
| `loggable` | names of arguments whose **values** may be written to logs |
| `-> Callable[[F], F]` | it returns a function that takes `F` and gives back the **same type** |

The last two rows mean the editor still knows the decorated function's arguments and return type.

```python
    def register(func: F) -> F:
```
The inner function: it receives the function under the `@`.

```python
        built = _build_tool(func, timeout, frozenset(loggable))
```
Builds a `Tool` from the function: the name from its name, the description from its docstring, and a Pydantic argument model from its parameters. A parameter called `ctx` is left out of the schema. `frozenset` is a set that cannot be changed.

```python
        if built.name in self._tools:
            raise ValueError(f"duplicate tool: {built.name}")
```
Two tools with one name would be confusing, so it fails.

```python
        self._tools[built.name] = built
        return func
```
Saves it in the dictionary, and gives back the **original** function. Nothing is wrapped, so the function can still be called and tested as usual. The checks and the timeout are applied by `registry.execute()`.

```python
    return register
```
`tool(...)` hands `register` to Python, which then applies it to the function.

## 5. How it is used
```python
registry = ToolRegistry()

@registry.tool(timeout=30, loggable=("max_results",))
async def search_docs(query: ..., ctx: ToolContext, max_results: ... = 5): ...
```
Behind the scenes:
```python
register = registry.tool(timeout=30, loggable=("max_results",))
search_docs = register(search_docs)
```

## 6. Why mistakes fail "at import time"
`_build_tool` refuses a tool with no docstring, a parameter with no type, `*args` or `**kwargs`, or a `loggable` name that is not an argument. Because decorators run when the file is loaded, **the app does not start** with a broken tool. It is better than finding out when a user asks a question.

## 7. A recipe for writing one
| I want to | Shape | Return |
|---|---|---|
| do something around each call (log, time, retry) | `decorator(func)` with a `wrapper` | the wrapper, with `@functools.wraps` |
| only register or check a function | `decorator(func)` | `func` itself |
| either, with settings | `outer(settings)` → `decorator(func)` | one more layer |

Code: [registry.py, lines 70-82](../../../ai-service/src/ai_service/services/tools/registry.py#L70-L82).

## Quick check
- What is `@tool(timeout=5)` short for?
- Which lines run when the file is loaded, and which when the tool is called?
- Why does my `register` return `func` and not a wrapper?
- When do I need `functools.wraps`?
