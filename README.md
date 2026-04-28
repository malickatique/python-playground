# Python Mastery Roadmap for Experienced Engineers

> **Designed for:** Engineers fluent in PHP/Laravel, Node.js/Express, and Java/Spring Boot.
> **Goal:** Master Python's syntax, idioms, ecosystem, and the *Pythonic* way of writing code, suitable for backend engineering and AI/ML work.
> **Format:** Incremental learning + reference guide. Each phase builds on the last.

---

## How to Use This Roadmap

- **Skim → Practice → Reference.** Read each phase top-to-bottom once, then build something small using its concepts, then return to it as a lookup.
- **Don't skip Phase 1.** Even seasoned engineers get bitten by Python's mutable defaults and scoping rules.
- **Run everything in REPL first.** Python's interactive shell (`python3` or `ipython`) is your best friend. Faster than Node's REPL for exploration.
- **Code along.** Every section has examples. Type them out — don't just read.

---

## The Roadmap at a Glance

| Phase | Topic | Why it matters |
|------|------|----------------|
| 1 | Environment & Mental Model | Python's runtime is unlike Node or JVM. Get this right first. |
| 2 | Core Syntax & Data Model | Everything is an object. Truly. |
| 3 | Functions, Scoping & Closures | LEGB rule, default arg trap, decorators. |
| 4 | Pythonic Idioms | Comprehensions, unpacking, EAFP vs LBYL. The "feel" of Python. |
| 5 | OOP, Magic Methods & Protocols | Duck typing > inheritance. Dunder methods are the API. |
| 6 | Type Hints & Static Analysis | Modern Python is typed. Treat it like TypeScript. |
| 7 | Iterators, Generators & Itertools | Lazy evaluation is a superpower. |
| 8 | Errors, Context Managers & Resources | `with` blocks, custom exceptions, `try/except/else/finally`. |
| 9 | Concurrency: asyncio, Threads, Processes | The GIL, when to use what. |
| 10 | Standard Library Tour | `pathlib`, `dataclasses`, `collections`, `functools`, `datetime`. |
| 11 | Packaging, Tooling & Project Layout | `uv`, `pyproject.toml`, `ruff`, `mypy`, `pytest`. |
| 12 | The Backend Ecosystem (Django) | Django + DRF, ORM, Admin, Celery. FastAPI/Pydantic as a side note. |

---

# Phase 1 — Environment & Mental Model

## 1.1 Install Python the Right Way

**Don't use system Python.** On macOS/Linux it's tied to the OS and missing tooling. On Windows, the Microsoft Store version has path quirks.

**Recommended (2026):** Use [`uv`](https://github.com/astral-sh/uv) from Astral. It's a Rust-based, all-in-one tool that replaces `pyenv`, `pip`, `venv`, `pip-tools`, and `poetry`. It's fast (10–100x pip), reliable, and what most modern Python shops are converging to.

```bash
# Install uv
curl -LsSf https://astral.sh/uv/install.sh | sh

# Install a specific Python version
uv python install 3.12

# Create a new project
uv init my-project
cd my-project

# Add a dependency
uv add fastapi

# Run a script in the project's venv
uv run python main.py
```

**Mental model parallel:**
- `uv` ≈ `npm` + `nvm` + `pnpm` rolled into one
- `pyproject.toml` ≈ `package.json`
- `uv.lock` ≈ `package-lock.json`
- `.venv/` ≈ `node_modules/` (per-project, isolated)

## 1.2 The Runtime Mental Model

Python is **interpreted, dynamically typed, garbage-collected, and reference-counted** with a cycle-detecting GC on top.

Three things to internalize coming from Java/Node:

1. **Everything is an object.** Functions, classes, modules, integers, even `None`. They all have `__class__`, `__dict__`, attributes, and can be passed around. There are no primitives.

2. **Variables are name bindings, not boxes.** `x = [1, 2, 3]` does not allocate a "list variable" — it binds the name `x` to a list object. Multiple names can bind to the same object. This matters enormously for mutable arguments.

3. **The GIL (Global Interpreter Lock).** CPython only runs one Python bytecode at a time per process, regardless of thread count. Threads are still useful for I/O-bound work but useless for CPU-bound parallelism. Use `multiprocessing` or `asyncio` instead. (Python 3.13+ has experimental free-threaded builds, but assume GIL for now.)

## 1.3 The REPL is Your Lab

```bash
python3            # Built-in REPL
ipython            # Better REPL: tab completion, syntax highlighting, magic commands
python3 -i file.py # Run file then drop into REPL with its state
```

In IPython, useful magics:
- `?obj` — quick docstring
- `??obj` — full source
- `%timeit expr` — micro-benchmark
- `%run file.py` — execute and import
- `%debug` — post-mortem debugger

## 1.4 Keep These Two Tabs Open Forever

- **Official docs:** https://docs.python.org/3/
- **Standard library reference:** https://docs.python.org/3/library/

Python's docs are unusually good. Use them as primary sources.

---

# Phase 2 — Core Syntax & Data Model

## 2.1 Indentation IS Syntax

No braces. A block is defined by indentation (4 spaces, by convention). Mixing tabs and spaces is a `SyntaxError` in Python 3. Configure your editor to insert 4 spaces on Tab.

```python
if user.is_active:
    send_email(user)
    log("sent")
else:
    log("skipped")
```

## 2.2 Built-in Types Cheat Sheet

| Python | Equivalent in JS / Java | Notes |
|---|---|---|
| `int` | BigInt / `long` | Arbitrary precision, no overflow |
| `float` | `number` / `double` | IEEE 754 |
| `bool` | `boolean` | `True` / `False`, capitalized |
| `str` | `string` / `String` | Immutable, Unicode |
| `bytes` | `Buffer` / `byte[]` | Immutable byte sequence |
| `list` | `Array` / `ArrayList` | Mutable, ordered |
| `tuple` | `Object.freeze([...])` | Immutable, ordered, hashable if elements are |
| `dict` | `Object` / `Map` / `HashMap` | Mutable, insertion-ordered (3.7+) |
| `set` | `Set` / `HashSet` | Unordered, unique |
| `frozenset` | — | Immutable set, hashable |
| `None` | `null` | Singleton, only one instance |

## 2.3 Strings

```python
# Three quote styles, identical semantically
s1 = 'hello'
s2 = "hello"
s3 = """multi
line"""

# f-strings (use these by default — like JS template literals)
name = "Malik"
greeting = f"Hello, {name}!"
calc = f"{2 + 2 = }"             # debug form: '2 + 2 = 4'
fmt = f"{3.14159:.2f}"           # '3.14'

# Common methods
"hello".upper()                  # 'HELLO'
"  pad  ".strip()                # 'pad'
"a,b,c".split(",")               # ['a','b','c']
",".join(["a","b","c"])          # 'a,b,c'
"hello".replace("l", "L")        # 'heLLo'
"hello".startswith("he")         # True

# Slicing (works on str, list, tuple, bytes)
s = "Pythonic"
s[0]      # 'P'
s[-1]     # 'c'
s[0:3]    # 'Pyt'
s[::-1]   # 'cinohtyP' — reverse
s[::2]    # 'Pteoi'    — every 2nd char
```

## 2.4 Lists, Tuples, Dicts, Sets

```python
# List — mutable, ordered
xs = [1, 2, 3]
xs.append(4)        # [1,2,3,4]
xs.extend([5,6])    # [1,2,3,4,5,6]
xs.pop()            # returns 6, list becomes [1,2,3,4,5]
xs[0] = 99
len(xs)             # 5
3 in xs             # True

# Tuple — immutable, ordered, often used for fixed-size records
point = (10, 20)
x, y = point        # unpacking

# Single-element tuple needs trailing comma
not_a_tuple = (1)   # int
yes_tuple   = (1,)  # tuple

# Dict — insertion-ordered since 3.7
user = {"name": "Malik", "role": "Lead Engineer"}
user["age"] = 30
user.get("missing", "default")     # safe access
"name" in user                     # membership check
for k, v in user.items(): ...
list(user.keys()), list(user.values())

# Set — unique, unordered
s = {1, 2, 3, 3}    # {1, 2, 3}
s.add(4)
s & {2, 4}          # intersection
s | {5}             # union
s - {1}             # difference

# Empty literals
empty_list  = []
empty_tuple = ()
empty_dict  = {}
empty_set   = set()  # NOT {} — that's a dict!
```

## 2.5 The Mutability Trap (Critical)

```python
a = [1, 2, 3]
b = a              # b is the SAME list, not a copy
b.append(4)
print(a)           # [1, 2, 3, 4]  ← surprised?

# To copy:
b = a.copy()       # shallow copy
b = a[:]           # also shallow copy
import copy
b = copy.deepcopy(a)  # for nested structures
```

This same gotcha applies to dicts, sets, and any mutable object passed as a function argument.

## 2.6 Truthiness

Python has clear "falsy" values: `False`, `None`, `0`, `0.0`, `""`, `[]`, `()`, `{}`, `set()`. Everything else is truthy. Prefer truthiness checks over explicit comparisons:

```python
# Pythonic
if items:           # checks non-empty
    process(items)

if user is None:    # check for None with `is`, never `==`
    return

# Not Pythonic
if len(items) > 0:
    ...
if user == None:
    ...
```

## 2.7 Operators You'll Actually Use

```python
# Numeric
7 / 2       # 3.5  — true division
7 // 2      # 3    — floor division
7 % 2       # 1    — modulo
2 ** 10     # 1024 — exponent (no Math.pow needed)

# Identity vs equality
a is b      # same object in memory
a == b      # logically equal (calls __eq__)

# Membership
"py" in "python"          # True
3 in [1, 2, 3]            # True

# Walrus (3.8+) — assignment expression
if (n := len(xs)) > 10:
    print(f"List too long: {n}")

# Conditional expression (ternary)
status = "adult" if age >= 18 else "minor"
```

---

# Phase 3 — Functions, Scoping & Closures

## 3.1 Function Definition

```python
def greet(name: str, greeting: str = "Hello") -> str:
    """Return a greeting. (This is the docstring.)"""
    return f"{greeting}, {name}!"

greet("Malik")                       # positional
greet("Malik", "Hi")                 # positional
greet(name="Malik", greeting="Hi")   # keyword
greet(greeting="Hi", name="Malik")   # any order with kwargs
```

## 3.2 Argument Types: `*args`, `**kwargs`, and Friends

```python
def f(a, b, *args, key=None, **kwargs):
    # a, b           — positional or keyword
    # *args          — extra positional, as a tuple
    # key=None       — keyword-only after *args
    # **kwargs       — extra keywords, as a dict
    print(a, b, args, key, kwargs)

f(1, 2, 3, 4, key="x", foo="bar")
# 1 2 (3, 4) x {'foo': 'bar'}
```

**Positional-only and keyword-only markers (3.8+):**

```python
def divide(a, b, /, *, precision=2):
    # a, b are positional-only (before /)
    # precision is keyword-only (after *)
    return round(a / b, precision)

divide(10, 3)                  # OK
divide(10, 3, precision=4)     # OK
divide(a=10, b=3)              # TypeError — positional only
divide(10, 3, 4)               # TypeError — keyword only
```

## 3.3 The Mutable Default Argument Trap

This bites everyone exactly once. Don't be everyone.

```python
# WRONG — default is evaluated ONCE, at function definition
def append_item(item, items=[]):
    items.append(item)
    return items

append_item(1)   # [1]
append_item(2)   # [1, 2]   ← same list!
append_item(3)   # [1, 2, 3]

# CORRECT
def append_item(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items
```

## 3.4 Scoping: The LEGB Rule

Name lookup order:
1. **L**ocal — current function
2. **E**nclosing — outer functions (for nested funcs)
3. **G**lobal — module-level
4. **B**uilt-in — `print`, `len`, etc.

```python
x = "global"

def outer():
    x = "enclosing"
    def inner():
        # x = "local"   # would shadow
        print(x)        # 'enclosing'
    inner()

outer()
```

To **mutate** an outer-scope variable, declare it:

```python
counter = 0
def increment():
    global counter
    counter += 1

def make_counter():
    n = 0
    def inc():
        nonlocal n   # not global, but enclosing
        n += 1
        return n
    return inc
```

## 3.5 First-Class Functions & Closures

Functions are objects. Pass them around, return them, store them in lists.

```python
def make_multiplier(factor):
    def multiply(x):
        return x * factor    # captures `factor` from enclosing scope
    return multiply

double = make_multiplier(2)
triple = make_multiplier(3)
double(5)   # 10
triple(5)   # 15
```

## 3.6 Lambdas

Anonymous functions, single expression only. Use sparingly — named functions are usually clearer.

```python
sorted(users, key=lambda u: u.name)
list(map(lambda x: x * 2, range(5)))   # but a comprehension is more Pythonic
```

## 3.7 Decorators

A decorator is a function that takes a function and returns a (usually wrapped) function. Same idea as Java annotations or Express middleware, but they're just functions.

```python
import functools
import time

def timing(fn):
    @functools.wraps(fn)   # preserves name, docstring, signature
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = fn(*args, **kwargs)
        elapsed = time.perf_counter() - start
        print(f"{fn.__name__} took {elapsed:.4f}s")
        return result
    return wrapper

@timing
def slow_function():
    time.sleep(0.5)

slow_function()   # prints 'slow_function took 0.5xxxs'
```

`@timing` is sugar for `slow_function = timing(slow_function)`.

**Decorators with arguments** require an extra layer:

```python
def retry(times=3):
    def decorator(fn):
        @functools.wraps(fn)
        def wrapper(*args, **kwargs):
            for attempt in range(times):
                try:
                    return fn(*args, **kwargs)
                except Exception:
                    if attempt == times - 1:
                        raise
        return wrapper
    return decorator

@retry(times=5)
def fetch_data(): ...
```

You'll see decorators everywhere: `@app.get("/users")` in FastAPI, `@pytest.fixture`, `@property`, `@staticmethod`, `@classmethod`, `@dataclass`, `@functools.cache`.

---

# Phase 4 — Pythonic Idioms

This phase is *the* difference between writing Python and writing Java-with-Python-syntax.

## 4.1 Comprehensions

The single most distinctive Python feature. They replace most uses of `map`, `filter`, and short loops.

```python
# List comprehension
squares = [x**2 for x in range(10)]
evens   = [x for x in range(20) if x % 2 == 0]
pairs   = [(x, y) for x in range(3) for y in range(3) if x != y]

# Dict comprehension
square_map = {x: x**2 for x in range(5)}
inverted   = {v: k for k, v in original.items()}

# Set comprehension
unique_lengths = {len(name) for name in names}

# Generator expression — same syntax, parentheses, lazy
total = sum(x**2 for x in range(1_000_000))   # no list materialized
```

**Rule:** if a comprehension gets nested or has multiple `if`/`for` clauses, refactor to a regular loop. Readability wins.

## 4.2 Unpacking

```python
# Tuple/list unpacking
a, b = 1, 2
a, b = b, a                   # swap, no temp variable
first, *rest = [1, 2, 3, 4]   # first=1, rest=[2,3,4]
*head, last = [1, 2, 3, 4]    # head=[1,2,3], last=4
a, _, c = (1, 2, 3)           # _ for ignored

# Dict unpacking with **
defaults = {"timeout": 30, "retries": 3}
overrides = {"timeout": 60}
config = {**defaults, **overrides}    # {'timeout': 60, 'retries': 3}

# Argument unpacking
def f(a, b, c): ...
args = [1, 2, 3]
f(*args)
kwargs = {"a": 1, "b": 2, "c": 3}
f(**kwargs)
```

## 4.3 EAFP vs LBYL

- **LBYL:** "Look Before You Leap" — check, then act. (Java/Node default.)
- **EAFP:** "Easier to Ask Forgiveness than Permission" — try, catch the failure. (Python default.)

```python
# LBYL (less Pythonic)
if "key" in d and isinstance(d["key"], int):
    value = d["key"]
else:
    value = 0

# EAFP (Pythonic)
try:
    value = int(d["key"])
except (KeyError, ValueError):
    value = 0
```

EAFP avoids race conditions and is often faster (no double lookup).

## 4.4 Iterating Properly

```python
# Don't do this (C/Java style)
for i in range(len(xs)):
    print(xs[i])

# Do this
for x in xs:
    print(x)

# Need the index? Use enumerate
for i, x in enumerate(xs):
    print(i, x)

# Two lists in parallel? zip
for name, age in zip(names, ages):
    print(name, age)

# Iterate dict keys/values/items
for key in d:                 # keys (default)
    ...
for value in d.values():
    ...
for key, value in d.items():
    ...

# Reverse / sort while iterating
for x in reversed(xs): ...
for x in sorted(xs, key=lambda x: x.priority, reverse=True): ...
```

## 4.5 Other Idioms Worth Memorizing

```python
# Default dict access
count = counts.get(key, 0)
counts[key] = counts.get(key, 0) + 1

# Or use Counter / defaultdict
from collections import Counter, defaultdict
c = Counter(["a", "b", "a", "c", "a"])  # {'a': 3, 'b': 1, 'c': 1}
d = defaultdict(list)
d["users"].append("Malik")               # no KeyError on first access

# any / all
if any(u.is_admin for u in users): ...
if all(x > 0 for x in numbers): ...

# String building — never use += in a loop
parts = []
for x in xs:
    parts.append(str(x))
result = "".join(parts)

# Or just
result = "".join(str(x) for x in xs)

# Ternary
status = "ok" if response.ok else "error"
```

---

# Phase 5 — OOP, Magic Methods & Protocols

## 5.1 Class Basics

```python
class User:
    # Class variable — shared across instances
    species = "human"

    def __init__(self, name: str, email: str):
        # Instance variables
        self.name = name
        self.email = email

    def greet(self) -> str:
        return f"Hi, I'm {self.name}"

    def __repr__(self) -> str:
        return f"User(name={self.name!r}, email={self.email!r})"

u = User("Malik", "malik@example.com")
u.greet()         # 'Hi, I'm Malik'
print(u)          # uses __repr__ if no __str__
```

Notes:
- `self` is explicit — Python doesn't auto-bind `this`.
- No `private`/`public`. Convention: `_name` is internal, `__name` triggers name mangling (use sparingly).
- No `new` keyword. `User(...)` is just calling the class.

## 5.2 Properties

The Pythonic way to expose computed/validated attributes.

```python
class Account:
    def __init__(self, balance: float):
        self._balance = balance

    @property
    def balance(self) -> float:
        return self._balance

    @balance.setter
    def balance(self, value: float) -> None:
        if value < 0:
            raise ValueError("Balance cannot be negative")
        self._balance = value

a = Account(100)
a.balance       # 100  — calls getter
a.balance = 50  # calls setter
a.balance = -1  # ValueError
```

You don't need getters/setters everywhere like Java — start with plain attributes, switch to `@property` if you need validation or computation.

## 5.3 Inheritance & MRO

```python
class Animal:
    def speak(self):
        return "..."

class Dog(Animal):
    def speak(self):
        return "Woof"

class Puppy(Dog):
    def speak(self):
        parent = super().speak()
        return f"{parent} (cute)"

Puppy().speak()   # 'Woof (cute)'
```

Python supports multiple inheritance using the **C3 linearization** for method resolution order:

```python
class A: pass
class B(A): pass
class C(A): pass
class D(B, C): pass
D.__mro__   # (D, B, C, A, object)
```

Use multiple inheritance sparingly; prefer composition or mixins.

## 5.4 Magic Methods (Dunders)

The "API" Python uses to make your objects behave like built-ins. There are dozens; these are the ones you'll actually use:

| Dunder | Triggers when | Example |
|---|---|---|
| `__init__` | Constructor | `User("Malik")` |
| `__repr__` | `repr(obj)`, debugger, REPL | `User(name='Malik')` |
| `__str__` | `str(obj)`, `print(obj)` | `Malik` |
| `__eq__`, `__hash__` | `==`, sets, dict keys | Always implement together |
| `__lt__`, `__le__`, etc. | `<`, `<=`, sorting | Or use `@functools.total_ordering` |
| `__len__` | `len(obj)` | |
| `__iter__`, `__next__` | `for x in obj` | |
| `__getitem__`, `__setitem__` | `obj[key]` | |
| `__contains__` | `x in obj` | |
| `__call__` | `obj()` — makes instance callable | |
| `__enter__`, `__exit__` | `with obj as x:` | |
| `__add__`, `__mul__`, etc. | `+`, `*` | Operator overloading |

```python
class Money:
    def __init__(self, amount, currency):
        self.amount = amount
        self.currency = currency

    def __repr__(self):
        return f"Money({self.amount}, {self.currency!r})"

    def __eq__(self, other):
        if not isinstance(other, Money):
            return NotImplemented
        return self.amount == other.amount and self.currency == other.currency

    def __hash__(self):
        return hash((self.amount, self.currency))

    def __add__(self, other):
        if self.currency != other.currency:
            raise ValueError("Currency mismatch")
        return Money(self.amount + other.amount, self.currency)

Money(10, "USD") + Money(5, "USD")   # Money(15, 'USD')
```

## 5.5 Duck Typing & Protocols

> "If it walks like a duck and quacks like a duck, it's a duck."

Python doesn't care about declared types — it cares about whether an object has the methods you call. This is **duck typing**.

```python
def total_length(items):
    return sum(len(item) for item in items)

total_length(["abc", "de"])           # 5
total_length([[1,2,3], [4,5]])        # 5
total_length([{"a":1}, {"b":2,"c":3}])# 3
```

Modern Python formalizes this with `typing.Protocol` (structural typing, like TypeScript interfaces):

```python
from typing import Protocol

class Sized(Protocol):
    def __len__(self) -> int: ...

def first_or_default(items: Sized) -> bool:
    return len(items) > 0
```

## 5.6 Dataclasses (Use These!)

Stop writing boilerplate `__init__`/`__repr__`/`__eq__`.

```python
from dataclasses import dataclass, field

@dataclass
class Transaction:
    id: str
    amount: float
    currency: str = "USD"
    tags: list[str] = field(default_factory=list)   # mutable defaults

t = Transaction(id="tx_1", amount=100.0)
print(t)   # Transaction(id='tx_1', amount=100.0, currency='USD', tags=[])
t == Transaction(id="tx_1", amount=100.0)   # True

@dataclass(frozen=True, slots=True)   # immutable, memory-efficient
class Point:
    x: float
    y: float
```

For data validation (input parsing, API bodies), graduate to **Pydantic** (Phase 12).

---

# Phase 6 — Type Hints & Static Analysis

Modern Python is typed Python. Treat type hints as you would TypeScript — they're not optional anymore in serious codebases. The runtime ignores them; tools like `mypy` and `pyright` enforce them.

## 6.1 The Basics

```python
def add(a: int, b: int) -> int:
    return a + b

name: str = "Malik"
ages: list[int] = [25, 30, 35]
config: dict[str, int] = {"port": 8080}
```

## 6.2 Common Types (Modern, 3.10+ Syntax)

```python
from typing import Optional, Any, Callable, Iterable, Iterator

# Nullable
user: User | None = find_user(id)        # 3.10+ syntax (preferred)
user: Optional[User] = find_user(id)     # older, equivalent

# Union
id: int | str

# Generics (built-in collections — 3.9+)
items: list[int]
mapping: dict[str, list[float]]
pair: tuple[int, str]
fixed_size: tuple[int, int, int]
any_size: tuple[int, ...]

# Callable
handler: Callable[[Request], Response]    # takes Request, returns Response
no_arg: Callable[[], None]

# Iterables vs lists — be permissive in inputs, specific in outputs
def process(items: Iterable[int]) -> list[int]:
    return [x * 2 for x in items]

# Any — disables checking, use sparingly
data: Any = json.loads(raw)
```

## 6.3 Generics

```python
from typing import TypeVar, Generic

T = TypeVar("T")

def first(items: list[T]) -> T | None:
    return items[0] if items else None

# 3.12+ has new generic syntax
def first[T](items: list[T]) -> T | None: ...

# Generic classes
class Stack[T]:
    def __init__(self) -> None:
        self._items: list[T] = []
    def push(self, item: T) -> None:
        self._items.append(item)
    def pop(self) -> T:
        return self._items.pop()
```

## 6.4 Tooling

```bash
# Add to your project
uv add --dev mypy ruff

# Type-check
uv run mypy src/

# Lint + format (replaces flake8, black, isort, pylint)
uv run ruff check .
uv run ruff format .
```

In `pyproject.toml`:

```toml
[tool.mypy]
strict = true
python_version = "3.12"

[tool.ruff]
line-length = 100
target-version = "py312"

[tool.ruff.lint]
select = ["E", "F", "I", "N", "UP", "B", "SIM", "RUF"]
```

---

# Phase 7 — Iterators, Generators & Itertools

## 7.1 The Iterator Protocol

Anything implementing `__iter__` (returns an iterator) and `__next__` (returns the next item or raises `StopIteration`) is iterable.

```python
class Countdown:
    def __init__(self, start):
        self.n = start
    def __iter__(self):
        return self
    def __next__(self):
        if self.n <= 0:
            raise StopIteration
        self.n -= 1
        return self.n + 1

for x in Countdown(3):
    print(x)   # 3, 2, 1
```

## 7.2 Generators — The Better Way

A function with `yield` becomes a generator. Each `yield` pauses execution and resumes on the next `next()` call. Lazy, memory-efficient, often replaces an iterator class.

```python
def countdown(start):
    while start > 0:
        yield start
        start -= 1

for x in countdown(3): print(x)

# Generators can be infinite — they're lazy
def naturals():
    n = 1
    while True:
        yield n
        n += 1

from itertools import islice
list(islice(naturals(), 5))   # [1, 2, 3, 4, 5]
```

**Use a generator when:**
- You're processing a large/streaming dataset (parsing log lines, reading huge files)
- The consumer doesn't need all items at once
- You want to compose pipelines

```python
def read_lines(path):
    with open(path) as f:
        for line in f:
            yield line.rstrip()

def parse_json(lines):
    for line in lines:
        yield json.loads(line)

def filter_errors(records):
    for r in records:
        if r.get("level") == "error":
            yield r

# Pipeline — nothing executes until you iterate
errors = filter_errors(parse_json(read_lines("app.log")))
for e in errors:
    handle(e)
```

## 7.3 The `itertools` Module — Memorize These

```python
import itertools as it

it.chain([1,2], [3,4])              # 1, 2, 3, 4
it.count(10)                        # 10, 11, 12, ...
it.cycle([1, 2])                    # 1, 2, 1, 2, ...
it.repeat("x", 3)                   # 'x', 'x', 'x'
it.takewhile(lambda x: x < 5, xs)
it.dropwhile(lambda x: x < 5, xs)
it.groupby(sorted_data, key=lambda r: r.user_id)
it.combinations([1,2,3], 2)         # (1,2), (1,3), (2,3)
it.permutations([1,2,3], 2)
it.product([1,2], ["a","b"])        # (1,'a'), (1,'b'), (2,'a'), (2,'b')
it.batched("ABCDEFG", 3)            # ('A','B','C'), ('D','E','F'), ('G',) [3.12+]
it.pairwise([1,2,3,4])              # (1,2), (2,3), (3,4)
```

---

# Phase 8 — Errors, Context Managers & Resources

## 8.1 Exception Handling

```python
try:
    result = risky()
except (ValueError, TypeError) as e:
    log.warning("bad input: %s", e)
    result = None
except Exception:
    log.exception("unexpected")
    raise               # re-raise
else:
    log.info("succeeded")    # only if no exception
finally:
    cleanup()                # always
```

Notes:
- Catch specific exceptions, not bare `except:` (which also catches `KeyboardInterrupt`).
- `log.exception(...)` automatically includes traceback. Use it inside `except` blocks.
- `raise` (alone) re-raises the current exception preserving the traceback.
- `raise NewError("...") from e` chains exceptions, preserving the cause.

## 8.2 Custom Exceptions

```python
class AppError(Exception):
    """Base class for application errors."""

class NotFoundError(AppError):
    pass

class ValidationError(AppError):
    def __init__(self, field: str, reason: str):
        super().__init__(f"{field}: {reason}")
        self.field = field
        self.reason = reason
```

Always inherit from `Exception`, not `BaseException`. Catch only what you can handle.

## 8.3 Context Managers (`with` statement)

The `with` block guarantees cleanup, like Java's try-with-resources or C#'s `using`.

```python
# File handling — always use with
with open("data.txt") as f:
    contents = f.read()
# file is closed even if read() raised

# Multiple resources
with open("in.txt") as src, open("out.txt", "w") as dst:
    dst.write(src.read())
```

**Build your own:**

```python
class Timer:
    def __enter__(self):
        self.start = time.perf_counter()
        return self
    def __exit__(self, exc_type, exc_val, exc_tb):
        self.elapsed = time.perf_counter() - self.start
        # Return True to suppress exception, falsy to propagate

with Timer() as t:
    do_work()
print(t.elapsed)
```

**Or with `contextlib`:**

```python
from contextlib import contextmanager

@contextmanager
def timer():
    start = time.perf_counter()
    try:
        yield
    finally:
        print(f"Took {time.perf_counter() - start:.3f}s")

with timer():
    do_work()
```

---

# Phase 9 — Concurrency: asyncio, Threads, Processes

## 9.1 The Decision Tree

```
Is the work I/O-bound? (network, DB, disk)
├── Yes → asyncio  (preferred for new code)
│         or threading (legacy / non-async libraries)
└── No (CPU-bound)
    └── multiprocessing  (GIL-free parallelism)
        or use a native lib (NumPy releases GIL)
```

## 9.2 asyncio — Native Async

If you've used Node, you already understand the event loop. Python's version is explicit: you mark functions with `async`, and you `await` coroutines.

```python
import asyncio
import httpx   # async HTTP client (or aiohttp)

async def fetch(url: str, client: httpx.AsyncClient) -> str:
    resp = await client.get(url)
    return resp.text

async def main():
    urls = ["https://httpbin.org/get"] * 10
    async with httpx.AsyncClient() as client:
        # Run concurrently — like Promise.all in JS
        results = await asyncio.gather(*(fetch(u, client) for u in urls))
    print(f"Got {len(results)} responses")

asyncio.run(main())
```

Key concepts:
- `async def` defines a **coroutine**. Calling it returns a coroutine object — it doesn't run until awaited or scheduled.
- `await expr` suspends until `expr` resolves.
- `asyncio.gather(*coros)` runs coroutines concurrently and returns a list of results.
- `asyncio.create_task(coro)` schedules a coroutine to run independently — like fire-and-forget.
- `asyncio.run(main())` is the entry point — typically called once at the top of an async program.
- Async and sync code don't mix freely. Don't call blocking I/O inside an async function — it stalls the loop. Use the async equivalent (`httpx`, `aiofiles`, `asyncpg`) or `await asyncio.to_thread(blocking_fn, ...)`.

```python
# TaskGroup (3.11+) — structured concurrency, cleaner than gather
async def main():
    async with asyncio.TaskGroup() as tg:
        t1 = tg.create_task(fetch_user(1))
        t2 = tg.create_task(fetch_orders(1))
    user, orders = t1.result(), t2.result()
```

## 9.3 Threads — for Legacy / Blocking I/O

```python
from concurrent.futures import ThreadPoolExecutor

with ThreadPoolExecutor(max_workers=10) as pool:
    results = list(pool.map(fetch_sync, urls))
```

The GIL means threads are useless for CPU work but fine for I/O.

## 9.4 Processes — for CPU-Bound Work

```python
from concurrent.futures import ProcessPoolExecutor

with ProcessPoolExecutor() as pool:
    results = list(pool.map(expensive_calc, inputs))
```

Each worker is a separate Python process — no GIL contention, but inputs/outputs must be picklable, and startup is slower.

---

# Phase 10 — Standard Library Tour

The "batteries included" claim is real. Memorize these modules — they prevent half the npm-style dependency sprawl.

## 10.1 `pathlib` — Modern File Paths

```python
from pathlib import Path

p = Path("data") / "users.json"
p.exists(), p.is_file(), p.is_dir()
p.read_text(), p.write_text("...")
p.read_bytes(), p.write_bytes(b"...")
p.parent, p.name, p.stem, p.suffix
list(Path(".").glob("**/*.py"))           # recursive find
p.mkdir(parents=True, exist_ok=True)
```

Forget `os.path.join` — use `pathlib`.

## 10.2 `dataclasses` — see Phase 5

## 10.3 `collections` — Specialized Containers

```python
from collections import Counter, defaultdict, deque, OrderedDict, ChainMap, namedtuple

Counter("mississippi")          # {'i': 4, 's': 4, 'p': 2, 'm': 1}
Counter(words).most_common(5)

dd = defaultdict(list)
dd["users"].append("Malik")     # no KeyError

q = deque([1,2,3], maxlen=5)    # O(1) append/popleft, ring buffer

ChainMap(local_config, defaults)  # search multiple dicts in order
```

## 10.4 `functools` — Higher-Order Helpers

```python
from functools import (
    cache, lru_cache, cached_property, partial, reduce, wraps, total_ordering
)

@cache                          # memoize all calls (3.9+)
def fib(n):
    return n if n < 2 else fib(n-1) + fib(n-2)

@lru_cache(maxsize=128)         # bounded memoization
def fetch(url): ...

class Report:
    @cached_property            # computed once per instance
    def summary(self): return expensive_calc(self.data)

double = partial(multiply, 2)   # bind first arg
```

## 10.5 `itertools` — see Phase 7

## 10.6 `datetime`, `zoneinfo`

```python
from datetime import datetime, date, time, timedelta, timezone
from zoneinfo import ZoneInfo   # 3.9+ — IANA tz database

now_utc = datetime.now(timezone.utc)
now_pkt = datetime.now(ZoneInfo("Asia/Karachi"))
later = now_utc + timedelta(hours=2, minutes=30)

# ALWAYS store timezone-aware datetimes. Naive datetimes are a footgun.
```

## 10.7 `json`, `csv`, `sqlite3`, `re`

```python
import json
data = json.loads(s)
s = json.dumps(data, indent=2, default=str)

import csv
with open("data.csv") as f:
    for row in csv.DictReader(f):
        print(row["name"])

import sqlite3
con = sqlite3.connect(":memory:")
con.execute("CREATE TABLE t (id, name)")
con.execute("INSERT INTO t VALUES (?, ?)", (1, "Malik"))

import re
m = re.search(r"(\d+)", "order 12345")
if m: print(m.group(1))
```

## 10.8 `logging` — Use This, Not `print`

```python
import logging
logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(name)s: %(message)s")
log = logging.getLogger(__name__)

log.info("user %s logged in", user_id)
log.exception("failed")   # inside except — includes traceback
```

## 10.9 `subprocess` — Shelling Out Safely

```python
import subprocess
result = subprocess.run(
    ["git", "rev-parse", "HEAD"],
    capture_output=True, text=True, check=True
)
print(result.stdout.strip())
```

Avoid `shell=True` unless you really need it — it's a shell injection risk.

---

# Phase 11 — Packaging, Tooling & Project Layout

## 11.1 The `src/` Layout

```
my-project/
├── pyproject.toml
├── README.md
├── uv.lock
├── src/
│   └── my_project/
│       ├── __init__.py
│       ├── api.py
│       ├── models.py
│       └── services/
│           ├── __init__.py
│           └── billing.py
└── tests/
    ├── __init__.py
    └── test_api.py
```

- `src/` layout prevents accidentally importing from the project root before installation.
- Every directory with `__init__.py` is a **package**. Use empty `__init__.py` to mark a folder as importable.

## 11.2 `pyproject.toml` (the only config file you need)

```toml
[project]
name = "my-project"
version = "0.1.0"
description = "A sample project"
requires-python = ">=3.12"
dependencies = [
    "fastapi>=0.115",
    "sqlalchemy>=2.0",
    "pydantic>=2.0",
]

[project.optional-dependencies]
dev = ["pytest", "mypy", "ruff"]

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.ruff]
line-length = 100

[tool.mypy]
strict = true
```

## 11.3 Day-to-Day Workflow with `uv`

```bash
uv init                       # create new project
uv add fastapi                # add runtime dep
uv add --dev pytest mypy ruff # add dev dep
uv sync                       # install everything from lockfile
uv run python script.py       # run inside venv
uv run pytest                 # run tests
uv lock --upgrade             # bump lockfile
uv tool install ruff          # global CLI tool (like pipx)
```

## 11.4 Testing with `pytest`

```python
# tests/test_billing.py
import pytest
from my_project.services.billing import calculate_total

def test_calculate_total_basic():
    assert calculate_total([10, 20, 30]) == 60

def test_calculate_total_empty():
    assert calculate_total([]) == 0

@pytest.mark.parametrize("items,expected", [
    ([1, 2, 3], 6),
    ([], 0),
    ([100], 100),
])
def test_calculate_total_parametric(items, expected):
    assert calculate_total(items) == expected

def test_negative_raises():
    with pytest.raises(ValueError, match="negative"):
        calculate_total([-1])

@pytest.fixture
def sample_user():
    return User(id=1, name="Test")

def test_user_greet(sample_user):
    assert sample_user.greet().startswith("Hi")
```

Run: `uv run pytest -v`. For coverage: `uv add --dev pytest-cov`, then `uv run pytest --cov=src`.

## 11.5 Imports

```python
# Absolute (preferred)
from my_project.services.billing import calculate_total

# Relative (within a package)
from .models import User           # same package
from ..utils import format_money   # parent package

# Don't:
from my_project.services.billing import *   # never use star imports in app code
```

---

# Phase 12 — The Backend Ecosystem (Django-focused)

This is where Python pays off for your day-to-day work. **Django is your stack**, and the good news is that coming from Laravel, you already understand 80% of Django's mental model — they're philosophical cousins, both inspired by the same "batteries included, convention over configuration, ORM + migrations + templates + admin + auth + CLI all in the box" school of thinking.

This phase covers Django end-to-end, plus the surrounding ecosystem (DRF, Celery, etc.) you'll reach for in real projects. FastAPI/Pydantic/SQLAlchemy are mentioned at the end as a side note for your Numeriv work, since they're a different paradigm worth knowing exists.

## 12.1 Django Mental Model — Coming from Laravel

The frameworks line up almost one-to-one. If you internalize the mapping below, half the Django learning curve disappears.

| Concept | Laravel | Django |
|---|---|---|
| Project structure | `app/`, `config/`, `routes/` | `<project>/`, `<app>/`, settings module |
| Modular unit | Service Provider / Module | **App** (a folder with models, views, urls, migrations) |
| Routing | `routes/web.php`, `Route::get(...)` | `urls.py`, `path("...", view)` |
| Controller | Controller class + methods | **View** (function or class-based) |
| Model | Eloquent Model | Django ORM Model |
| Migrations | `php artisan make:migration` | `python manage.py makemigrations` |
| Validation | Form Request | **Form** or DRF **Serializer** |
| Templating | Blade (`.blade.php`) | Django Templates (`.html`) |
| Auth | `auth.php` config + guards | `django.contrib.auth` (built-in) |
| Admin UI | Nova / Filament (paid/extra) | **Django Admin** (free, built-in, auto-generated) |
| Middleware | HTTP middleware classes | Middleware classes (almost identical) |
| Console commands | Artisan | `manage.py` + custom management commands |
| Queues | Laravel Queue | Celery (separate library) |
| Events | Event/Listener | Signals |
| ENV config | `.env` + `config/*.php` | `settings.py` + `django-environ` or `os.environ` |
| Testing | PHPUnit + Laravel test helpers | `pytest` + `pytest-django` (preferred) |

**One mental shift to make:** Laravel projects are typically *one application*. Django projects are typically *one project containing multiple apps*. An "app" in Django is a self-contained, reusable bundle (e.g., `users`, `billing`, `reports`). Aim for small focused apps; resist the urge to put everything in one.

## 12.2 Project Setup

```bash
# Create project with uv
uv init billing-platform
cd billing-platform

# Install Django
uv add django psycopg[binary] django-environ

# Create the project skeleton
uv run django-admin startproject config .
# `.` puts manage.py at repo root; `config` is the settings package name
# (calling it `config` instead of repeating the project name is a common convention)

# Create your first app
uv run python manage.py startapp billing

# Run dev server
uv run python manage.py runserver
```

Resulting layout (recommended):

```
billing-platform/
├── manage.py
├── pyproject.toml
├── uv.lock
├── config/                    # Project settings (the "Django project")
│   ├── __init__.py
│   ├── settings/
│   │   ├── __init__.py
│   │   ├── base.py            # Shared
│   │   ├── dev.py             # DEBUG=True, SQLite or local Postgres
│   │   └── prod.py            # DEBUG=False, real DB, etc.
│   ├── urls.py                # Root URL conf
│   ├── wsgi.py                # WSGI entry (gunicorn)
│   └── asgi.py                # ASGI entry (uvicorn/daphne, for async)
├── apps/                      # All your business apps
│   ├── billing/
│   │   ├── __init__.py
│   │   ├── apps.py
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── urls.py
│   │   ├── admin.py
│   │   ├── forms.py
│   │   ├── serializers.py     # if using DRF
│   │   ├── services.py        # business logic — keep models thin
│   │   ├── tests/
│   │   └── migrations/
│   └── users/
└── tests/
```

**Tip:** add the `apps/` dir to `INSTALLED_APPS` like `"apps.billing"` and adjust `BASE_DIR` so Django finds them. Many tutorials skip the `apps/` folder; with multiple apps, having it pays off.

## 12.3 Models & ORM

The Django ORM is Active Record style, like Eloquent. You define a class, it maps to a table.

```python
# apps/billing/models.py
from django.db import models
from django.conf import settings

class Customer(models.Model):
    name = models.CharField(max_length=200)
    email = models.EmailField(unique=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        ordering = ["-created_at"]
        indexes = [models.Index(fields=["email"])]

    def __str__(self) -> str:
        return self.name


class Invoice(models.Model):
    class Status(models.TextChoices):
        DRAFT = "draft", "Draft"
        SENT = "sent", "Sent"
        PAID = "paid", "Paid"
        VOID = "void", "Void"

    customer = models.ForeignKey(
        Customer, on_delete=models.PROTECT, related_name="invoices"
    )
    issued_by = models.ForeignKey(
        settings.AUTH_USER_MODEL, on_delete=models.SET_NULL, null=True
    )
    number = models.CharField(max_length=32, unique=True)
    amount = models.DecimalField(max_digits=12, decimal_places=2)
    currency = models.CharField(max_length=3, default="AED")
    status = models.CharField(
        max_length=16, choices=Status.choices, default=Status.DRAFT
    )
    issued_at = models.DateField()

    def __str__(self) -> str:
        return f"{self.number} ({self.status})"
```

### Querying — the ORM cheat sheet

```python
# Eloquent-style chainable, lazy querysets
Invoice.objects.all()
Invoice.objects.filter(status="paid")
Invoice.objects.filter(amount__gte=1000, currency="AED")
Invoice.objects.exclude(status="void")
Invoice.objects.get(pk=1)               # raises DoesNotExist if missing
Invoice.objects.filter(...).first()     # returns None if missing

# Lookups (the __ syntax)
Invoice.objects.filter(issued_at__year=2026)
Invoice.objects.filter(customer__email__icontains="@vaultspay")
Invoice.objects.filter(number__startswith="INV-")

# Ordering, limit
Invoice.objects.order_by("-issued_at")[:10]

# Aggregates
from django.db.models import Sum, Count, Avg, F, Q
Invoice.objects.aggregate(total=Sum("amount"))
Customer.objects.annotate(invoice_count=Count("invoices")).order_by("-invoice_count")

# Q objects for OR / complex conditions
Invoice.objects.filter(Q(status="sent") | Q(status="paid"))

# F expressions reference DB-side values
Invoice.objects.filter(amount__gt=F("customer__credit_limit"))
Invoice.objects.update(amount=F("amount") * 1.05)   # bulk DB-side update

# Eager loading — Django's equivalent of Eloquent `with()`
Invoice.objects.select_related("customer", "issued_by")          # FK / one-to-one (JOIN)
Customer.objects.prefetch_related("invoices")                    # reverse FK / M2M (separate query)

# Raw SQL escape hatch
Invoice.objects.raw("SELECT * FROM billing_invoice WHERE ...")
```

**Performance gotcha:** the N+1 query problem is alive and well. Always reach for `select_related` / `prefetch_related` when iterating querysets that touch related objects. The `django-debug-toolbar` package surfaces these in dev.

### Migrations

```bash
uv run python manage.py makemigrations billing   # generate from model changes
uv run python manage.py migrate                  # apply
uv run python manage.py showmigrations           # status
uv run python manage.py sqlmigrate billing 0003  # show SQL without applying
uv run python manage.py migrate billing 0002     # roll back to a specific migration
```

Migrations are auto-generated, version-controlled Python files (not SQL). Check them in. If a generated migration looks wrong, edit it before applying.

## 12.4 Views, URLs & Templates

### URLs

```python
# config/urls.py (root)
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path("admin/", admin.site.urls),
    path("billing/", include("apps.billing.urls")),
    path("api/", include("apps.billing.api_urls")),
]

# apps/billing/urls.py
from django.urls import path
from . import views

app_name = "billing"
urlpatterns = [
    path("", views.invoice_list, name="invoice-list"),
    path("<int:pk>/", views.invoice_detail, name="invoice-detail"),
    path("new/", views.InvoiceCreateView.as_view(), name="invoice-create"),
]
```

Reverse a URL by name: `reverse("billing:invoice-detail", args=[42])` — equivalent to Laravel's `route('invoices.show', 42)`.

### Function-Based Views (FBVs) — start here

```python
# apps/billing/views.py
from django.shortcuts import render, get_object_or_404, redirect
from django.contrib.auth.decorators import login_required
from .models import Invoice
from .forms import InvoiceForm

@login_required
def invoice_list(request):
    invoices = (
        Invoice.objects
        .select_related("customer")
        .filter(customer__owner=request.user)
        .order_by("-issued_at")
    )
    return render(request, "billing/invoice_list.html", {"invoices": invoices})

@login_required
def invoice_detail(request, pk: int):
    invoice = get_object_or_404(Invoice, pk=pk, customer__owner=request.user)
    return render(request, "billing/invoice_detail.html", {"invoice": invoice})
```

### Class-Based Views (CBVs) — for the common cases

```python
from django.views.generic import ListView, DetailView, CreateView, UpdateView
from django.contrib.auth.mixins import LoginRequiredMixin
from django.urls import reverse_lazy

class InvoiceListView(LoginRequiredMixin, ListView):
    model = Invoice
    template_name = "billing/invoice_list.html"
    paginate_by = 25

    def get_queryset(self):
        return super().get_queryset().filter(customer__owner=self.request.user)

class InvoiceCreateView(LoginRequiredMixin, CreateView):
    model = Invoice
    form_class = InvoiceForm
    success_url = reverse_lazy("billing:invoice-list")
```

**Rule of thumb:** CBVs for plain CRUD where defaults fit; FBVs when logic gets custom. Don't fight the framework either way.

### Templates (Django Template Language) — like Blade

```django
{# templates/billing/invoice_list.html #}
{% extends "base.html" %}
{% block content %}
<h1>Invoices</h1>
<ul>
  {% for inv in invoices %}
    <li>
      <a href="{% url 'billing:invoice-detail' inv.pk %}">{{ inv.number }}</a>
      — {{ inv.amount|floatformat:2 }} {{ inv.currency }}
      {% if inv.status == "paid" %}<span class="ok">✓</span>{% endif %}
    </li>
  {% empty %}
    <li>No invoices yet.</li>
  {% endfor %}
</ul>
{% endblock %}
```

DTL is intentionally less powerful than Blade or Jinja — you can't put arbitrary Python in templates. That's a feature, not a limitation: it forces logic back into views/services.

## 12.5 Forms & Validation

Two flavours, depending on whether you're rendering HTML forms or building an API.

### `forms.Form` / `ModelForm` — for server-rendered HTML

```python
# apps/billing/forms.py
from django import forms
from .models import Invoice

class InvoiceForm(forms.ModelForm):
    class Meta:
        model = Invoice
        fields = ["customer", "number", "amount", "currency", "issued_at"]

    def clean_amount(self):
        amount = self.cleaned_data["amount"]
        if amount <= 0:
            raise forms.ValidationError("Amount must be positive.")
        return amount
```

Like Laravel's Form Requests: validation lives on the form, the view stays clean.

### DRF Serializers — for JSON APIs

See section 12.7.

## 12.6 The Admin (Free Superpower)

Laravel Nova/Filament cost money and effort. Django Admin is built-in, automatic, and excellent for internal tools, ops dashboards, and CRUD for non-developers — exactly the kind of thing a TPM/Lead Engineer ends up needing for compliance review, ops, etc.

```python
# apps/billing/admin.py
from django.contrib import admin
from .models import Customer, Invoice

@admin.register(Customer)
class CustomerAdmin(admin.ModelAdmin):
    list_display = ("name", "email", "created_at")
    search_fields = ("name", "email")

@admin.register(Invoice)
class InvoiceAdmin(admin.ModelAdmin):
    list_display = ("number", "customer", "amount", "currency", "status", "issued_at")
    list_filter = ("status", "currency", "issued_at")
    search_fields = ("number", "customer__name", "customer__email")
    autocomplete_fields = ("customer",)
    readonly_fields = ("created_at",) if False else ()
    date_hierarchy = "issued_at"
```

Create a superuser and log in:
```bash
uv run python manage.py createsuperuser
# then visit /admin/
```

## 12.7 Django REST Framework (DRF) — JSON APIs

Django itself can serve JSON, but DRF is the de facto standard for proper REST APIs. It maps cleanly to Laravel's API resource controllers.

```bash
uv add djangorestframework
```

```python
# apps/billing/serializers.py
from rest_framework import serializers
from .models import Invoice, Customer

class CustomerSerializer(serializers.ModelSerializer):
    class Meta:
        model = Customer
        fields = ["id", "name", "email", "created_at"]

class InvoiceSerializer(serializers.ModelSerializer):
    customer = CustomerSerializer(read_only=True)
    customer_id = serializers.PrimaryKeyRelatedField(
        queryset=Customer.objects.all(), source="customer", write_only=True
    )

    class Meta:
        model = Invoice
        fields = ["id", "number", "amount", "currency", "status",
                  "issued_at", "customer", "customer_id"]
        read_only_fields = ["id", "status"]

    def validate_amount(self, value):
        if value <= 0:
            raise serializers.ValidationError("Amount must be positive.")
        return value
```

```python
# apps/billing/api_views.py
from rest_framework import viewsets, permissions
from .models import Invoice
from .serializers import InvoiceSerializer

class InvoiceViewSet(viewsets.ModelViewSet):
    serializer_class = InvoiceSerializer
    permission_classes = [permissions.IsAuthenticated]

    def get_queryset(self):
        return (
            Invoice.objects
            .select_related("customer")
            .filter(customer__owner=self.request.user)
        )
```

```python
# apps/billing/api_urls.py
from rest_framework.routers import DefaultRouter
from .api_views import InvoiceViewSet

router = DefaultRouter()
router.register(r"invoices", InvoiceViewSet, basename="invoice")
urlpatterns = router.urls
```

That's a full CRUD API with list/retrieve/create/update/delete, pagination, filtering, and auth. Like Laravel's `Route::apiResource(...)` plus an API Resource class.

**Companion packages worth knowing:**
- `drf-spectacular` — OpenAPI/Swagger schema generation
- `django-filter` — declarative filterset classes for query params
- `djangorestframework-simplejwt` — JWT auth
- `django-cors-headers` — CORS

## 12.8 Authentication, Permissions & Settings

### Auth (built-in)

`django.contrib.auth` ships with: User model, password hashing (PBKDF2 by default), login/logout views, password reset flow, groups, permissions. No extra package needed for basics.

**Custom user model** is recommended from day one (hard to swap later):

```python
# apps/users/models.py
from django.contrib.auth.models import AbstractUser
class User(AbstractUser):
    phone = models.CharField(max_length=20, blank=True)

# settings/base.py
AUTH_USER_MODEL = "users.User"
```

### Permissions

Three layers:
1. **Per-user / per-group** permissions on models (auto-created: `add_invoice`, `change_invoice`, etc.)
2. **View-level** decorators / mixins: `@login_required`, `@permission_required("billing.add_invoice")`, `LoginRequiredMixin`, `PermissionRequiredMixin`
3. **Object-level** with `django-guardian` if needed

For row-level multitenancy (the "user can only see their own data" pattern) you typically filter in `get_queryset()` as shown above.

### Settings

```python
# config/settings/base.py
from pathlib import Path
import environ

BASE_DIR = Path(__file__).resolve().parent.parent.parent
env = environ.Env()
environ.Env.read_env(BASE_DIR / ".env")

SECRET_KEY = env("DJANGO_SECRET_KEY")
DEBUG = env.bool("DJANGO_DEBUG", default=False)
ALLOWED_HOSTS = env.list("DJANGO_ALLOWED_HOSTS", default=[])

DATABASES = {"default": env.db("DATABASE_URL")}

INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
    "rest_framework",
    "apps.users",
    "apps.billing",
]
```

The split-settings pattern (`base.py` → `dev.py` / `prod.py`) is cleaner than one giant `settings.py`. Set `DJANGO_SETTINGS_MODULE=config.settings.dev` in your env.

## 12.9 Background Jobs — Celery

Django doesn't ship with a queue. Celery is the standard. Coming from Laravel Queue, the concepts map directly: queue, worker, job, broker, scheduler.

```bash
uv add celery redis django-celery-beat django-celery-results
```

```python
# config/celery.py
import os
from celery import Celery

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings.dev")
app = Celery("billing_platform")
app.config_from_object("django.conf:settings", namespace="CELERY")
app.autodiscover_tasks()

# apps/billing/tasks.py
from celery import shared_task
from .models import Invoice

@shared_task
def send_invoice_email(invoice_id: int) -> None:
    inv = Invoice.objects.select_related("customer").get(pk=invoice_id)
    # ... send email ...
```

```python
# Calling from a view / service
send_invoice_email.delay(invoice.id)              # fire-and-forget
send_invoice_email.apply_async((invoice.id,), countdown=60)   # delayed
```

Run a worker: `uv run celery -A config worker -l info`. Schedule periodic tasks with **django-celery-beat**.

## 12.10 Testing

`pytest` + `pytest-django` is preferred over Django's built-in `TestCase` runner. Faster, cleaner fixtures, parametrize support.

```bash
uv add --dev pytest pytest-django factory-boy
```

```ini
# pyproject.toml
[tool.pytest.ini_options]
DJANGO_SETTINGS_MODULE = "config.settings.dev"
python_files = ["test_*.py", "*_test.py"]
```

```python
# apps/billing/tests/test_invoice.py
import pytest
from decimal import Decimal
from apps.billing.models import Invoice, Customer

@pytest.mark.django_db
def test_invoice_str_representation():
    customer = Customer.objects.create(name="VaultsPay", email="ops@vaultspay.com")
    inv = Invoice.objects.create(
        customer=customer, number="INV-001",
        amount=Decimal("100.00"), issued_at="2026-01-01",
    )
    assert str(inv) == "INV-001 (draft)"

@pytest.mark.django_db
def test_invoice_list_view(client, django_user_model):
    user = django_user_model.objects.create_user("malik", password="pw")
    client.force_login(user)
    resp = client.get("/billing/")
    assert resp.status_code == 200
```

`factory-boy` (or `model-bakery`) for test data factories — equivalent to Laravel Factories.

## 12.11 Sync vs Async Django

Modern Django (4.1+) supports async views, ORM operations (`.afilter()`, `.aget()`, `async for`), and middleware. But the ecosystem is still partly sync (admin, many third-party packages). Practical rule:

- **Default to sync views.** They're simpler, fully supported, and fast enough for most workloads.
- **Use async views** for endpoints with concurrent outbound I/O (calling 3–5 external APIs in parallel, streaming responses, websockets via Django Channels).
- **Don't try to make everything async.** If you genuinely need an async-first framework, that's where FastAPI fits.

## 12.12 Production Deployment Stack (Quick Reference)

A typical Django prod setup:
- **App server:** `gunicorn` (sync) or `uvicorn` workers behind gunicorn (for async)
- **Reverse proxy:** Nginx / Caddy / a cloud load balancer
- **DB:** PostgreSQL (Django's first-class DB)
- **Cache:** Redis
- **Static files:** `whitenoise` (simple) or S3/CDN (`django-storages`)
- **Worker:** Celery + Redis/RabbitMQ broker
- **Monitoring:** Sentry (`sentry-sdk[django]`), structured logging, OpenTelemetry

## 12.13 The Django Ecosystem — Packages Worth Knowing

| Need | Package |
|---|---|
| Env-based settings | `django-environ` |
| Static files in prod | `whitenoise` or `django-storages` |
| Better admin UX | `django-import-export`, `django-admin-interface` |
| Filtering | `django-filter` |
| OpenAPI for DRF | `drf-spectacular` |
| JWT auth | `djangorestframework-simplejwt` |
| Background jobs | `celery` + `django-celery-beat` |
| Caching | `django-redis` |
| Debug | `django-debug-toolbar`, `django-extensions` |
| Permissions (object-level) | `django-guardian` |
| Audit logging | `django-auditlog` or `django-simple-history` |
| Health checks | `django-health-check` |
| Multi-tenancy | `django-tenants` (schema-per-tenant) |
| WebSockets / async messaging | `channels` + `channels-redis` |

## 12.14 Side Note — When You Step Out of Django

For your **Numeriv** side project, you've chosen a different stack and that's the right call for that use case (async-heavy LLM pipelines, lighter weight). Here's the one-paragraph orientation per piece, since you'll bounce between worlds:

- **FastAPI** — the async web framework. Like Express with type hints. Great for AI/LLM backends, microservices, and anything I/O heavy where you want native async. Auto-generates OpenAPI docs from type hints. Pairs naturally with Pydantic.
- **Pydantic v2** — runtime data validation from type hints. Use it for API schemas, config, LLM structured outputs, and any boundary where untrusted data enters your system. Roughly: Pydantic is to FastAPI what DRF Serializers are to Django.
- **SQLAlchemy 2.0** — the ORM you'd use without Django. More powerful and explicit than Django's ORM, supports both sync and async natively, but you write more boilerplate. Pair with **Alembic** for migrations.
- **`httpx`** — the modern HTTP client (sync + async + HTTP/2). Use everywhere instead of `requests` for new code.
- **LLM tooling:** `ollama` Python client for local models, `openai`/`anthropic` SDKs for hosted, `instructor` for Pydantic-validated structured outputs, `pymupdf` for PDFs, `tiktoken` for token counting.

```python
# Numeriv-style: structured LLM output
import ollama
from pydantic import BaseModel

class TransactionEnrichment(BaseModel):
    category: str
    merchant_clean: str
    confidence: float

response = ollama.chat(
    model="qwen2.5:7b-instruct",
    messages=[{"role": "user", "content": f"Categorize: {raw_tx}\nReturn JSON..."}],
    format="json",
)
parsed = TransactionEnrichment.model_validate_json(response["message"]["content"])
```

The good news: everything from Phases 1–11 applies identically to both stacks. The framework differs; the language doesn't.

---

# Suggested 12-Week Learning Plan

If you want a calendar:

| Week | Focus | Deliverable |
|------|-------|------|
| 1 | Phase 1–2: setup + syntax | REPL drills, port a small Node script to Python |
| 2 | Phase 3: functions & decorators | Build a `@retry` and `@timing` decorator from scratch |
| 3 | Phase 4: idioms | Rewrite a Java/Node module Pythonically |
| 4 | Phase 5: OOP & dunders | Implement a `Money` class with full operator support |
| 5 | Phase 6: types | Add type hints to Week 4's code, run `mypy --strict` |
| 6 | Phase 7: generators | Build a streaming log parser with generator pipeline |
| 7 | Phase 8: errors & context managers | Custom exception hierarchy + a DB transaction `with` block |
| 8 | Phase 9: asyncio | Concurrent web scraper using `asyncio` + `httpx` |
| 9 | Phase 10–11: stdlib + tooling | Set up a real project: `uv`, `ruff`, `mypy`, `pytest`, CI |
| 10 | Phase 12a: Django basics | Build a CRUD app with models, views, templates, admin |
| 11 | Phase 12b: DRF + Celery | Add a JSON API with DRF, plus a background job with Celery |
| 12 | Capstone | Ship a small internal tool end-to-end (e.g., a VaultsPay-adjacent compliance/admin service) |

---

# Resources Worth Bookmarking

- **Official Python docs:** https://docs.python.org/3/
- **Django docs:** https://docs.djangoproject.com/ — the famous Django tutorial is genuinely worth doing front-to-back
- **Django REST Framework:** https://www.django-rest-framework.org/
- **Classy Class-Based Views:** https://ccbv.co.uk/ — invaluable cheat sheet for CBVs
- **Two Scoops of Django** (Daniel & Audrey Roy Greenfeld) — the standard Django best-practices book
- **Real Python:** https://realpython.com/ (high-quality tutorials, lots of Django content)
- **PEP 8 (style guide):** https://peps.python.org/pep-0008/
- **PEP 20 (Zen of Python):** `python3 -c "import this"`
- **PEPs in general:** https://peps.python.org/ — read PEPs for features as they ship
- **`uv` docs:** https://docs.astral.sh/uv/
- **Fluent Python (Luciano Ramalho), 2nd ed.** — the single best Python book once you know the basics
- **FastAPI docs:** https://fastapi.tiangolo.com/ — for your Numeriv work
- **SQLAlchemy 2.0 unified tutorial:** https://docs.sqlalchemy.org/en/20/tutorial/ — for your Numeriv work

---

# The Zen of Python (read this often)

```
Beautiful is better than ugly.
Explicit is better than implicit.
Simple is better than complex.
Complex is better than complicated.
Flat is better than nested.
Sparse is better than dense.
Readability counts.
Special cases aren't special enough to break the rules.
Although practicality beats purity.
Errors should never pass silently.
Unless explicitly silenced.
In the face of ambiguity, refuse the temptation to guess.
There should be one-- and preferably only one --obvious way to do it.
...
```

When in doubt, choose the simpler, more explicit, more readable option. That's the Pythonic way.# python-playground
