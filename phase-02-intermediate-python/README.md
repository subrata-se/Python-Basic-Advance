# Phase 2: Intermediate Python

[Back to main roadmap](../README.md)

This phase builds deeper understanding of how Python objects behave, how references work, how data can be processed lazily, and how reusable abstractions like iterators, generators, closures, decorators, serialization, context managers, standard-library tools, and testing patterns work in real Python code.

By the end of this phase, you should be comfortable with object identity, references, mutability, memory references, comprehensions, iterators, generators, closures, decorators, serialization, context managers, standard library usage, and testing intermediate Python code.

## Modules Roadmap

| Module | Context |
|--------|---------|
| [Module 1: Object Identity](module-01-object-identity/README.md) | Understand how Python names reference objects, and how identity, equality, references, mutation, rebinding, and copying differ. |
| [Module 2: Memory References](module-02-memory-references/README.md) | Understand how stack frames, heap objects, local variables, references, and object lifetimes work together in Python. |
| [Module 3: Comprehensions](module-03-comprehensions/README.md) | Understand how Python builds lists, dictionaries, sets, and generator expressions for concise data transformation and filtering. |
| [Module 4: Iterators](module-04-iterators/README.md) | Understand how Python consumes data one item at a time through iterable and iterator protocols. |
| [Module 5: Generators](module-05-generators/README.md) | Understand how Python pauses and resumes execution with `yield` for lazy, streaming, and memory-efficient processing. |
| [Module 6: Closures](module-06-closures/README.md) | Understand how nested functions preserve state from enclosing scopes without always needing a class. |
| [Module 7: Decorators](module-07-decorators/README.md) | Understand how Python wraps functions and classes to add reusable behavior such as logging, timing, retries, validation, and caching. |
| [Module 8: Serialization and Deserialization](module-08-serialization-and-deserialization/README.md) | Understand how Python data is converted to and from JSON, CSV, pickle, and other formats for storage, transport, caching, and message payloads. |
| [Module 9: Context Managers](module-09-context-managers/README.md) | Understand how Python manages setup and cleanup for files, locks, transactions, temporary resources, and exception-safe operations. |
| [Module 10: Standard Library](module-10-standard-library/README.md) | Understand how built-in Python modules solve common production tasks before adding external dependencies. |
| [Module 11: Testing Python Code](module-11-testing-python-code/README.md) | Understand how to organize larger PyTest suites with fixtures, marks, coverage, monkeypatching, and stable test design. |

## Production Scenarios

## 1. Debugging Shared Reference Bugs

**Production Scenario**

A nested list or dictionary is passed across services or helper functions. One function mutates it, and another part of the code unexpectedly sees changed data.

**Example**

```python
payload = {"tags": ["python", "backend"]}

copy_payload = payload
copy_payload["tags"].append("lead")

print(payload)
```

Output:

```text
{'tags': ['python', 'backend', 'lead']}
```

**Explanation**

Both `payload` and `copy_payload` point to the same dictionary. Assignment does not copy the object; it creates another reference to the same object.

## 2. Safely Copying Nested Payloads

**Production Scenario**

You need to modify request data before processing, but you must not mutate the original payload.

**Example**

```python
import copy

original_payload = {
    "user": {
        "name": "Subrata",
        "skills": ["Python", "Django"],
    }
}

new_payload = copy.deepcopy(original_payload)
new_payload["user"]["skills"].append("FastAPI")

print(original_payload["user"]["skills"])
print(new_payload["user"]["skills"])
```

**Explanation**

`deepcopy` recursively copies nested objects. Use it when nested data must be modified independently. Avoid it for very large objects unless necessary because it has memory and CPU cost.

## 3. Understanding Mutation vs Rebinding

**Production Scenario**

A function modifies a list passed to it, but rebinding the variable inside another function does not affect the caller.

**Example**

```python
def mutate(items):
    items.append(4)


def rebind(items):
    items = [100, 200]


numbers = [1, 2, 3]

mutate(numbers)
print(numbers)

rebind(numbers)
print(numbers)
```

**Explanation**

Mutation changes the original object. Rebinding only changes the local variable to point to a new object.

## 4. Avoiding `is` for Value Comparison

**Production Scenario**

A production bug happens because code compares strings or numbers using `is` instead of `==`.

**Bad Example**

```python
status = "SUCCESS"

if status is "SUCCESS":
    print("Payment completed")
```

**Better Example**

```python
status = "SUCCESS"

if status == "SUCCESS":
    print("Payment completed")
```

**Explanation**

`is` checks object identity. `==` checks value equality. Use `is` for `None` and singleton identity checks, not normal business-value comparison.

## 5. Debugging Object Lifetime in Workers

**Production Scenario**

A long-running worker keeps growing in memory because objects are still referenced by a global list or cache.

**Example**

```python
processed_payloads = []


def process(payload):
    processed_payloads.append(payload)
```

**Explanation**

Every payload stays alive because the global list still references it. Python cannot free objects that are still reachable.

## 6. Using Comprehensions for Clean Data Transformation

**Production Scenario**

You need to clean and normalize emails from a list of user records.

**Example**

```python
users = [
    {"email": " A@Test.Com "},
    {"email": "B@Test.Com"},
    {"email": ""},
]

emails = [
    user["email"].strip().lower()
    for user in users
    if user["email"].strip()
]

print(emails)
```

**Explanation**

Comprehensions are useful for simple transformation and filtering. They should remain readable.

## 7. Avoiding Overly Complex Comprehensions

**Production Scenario**

A nested comprehension becomes hard to review and debug.

**Bad Example**

```python
result = [x * y for x in range(5) for y in range(5) if x % 2 == 0 if y % 2 == 1]
```

**Better Example**

```python
result = []

for x in range(5):
    if x % 2 != 0:
        continue

    for y in range(5):
        if y % 2 == 1:
            result.append(x * y)
```

**Explanation**

Comprehensions are not always better. If logic becomes complex, use normal loops for readability.

## 8. Using Generator Expressions for Memory Efficiency

**Production Scenario**

You need to sum values from a large iterable without creating a full intermediate list.

**Example**

```python
numbers = range(1_000_000)

total = sum(number * number for number in numbers)

print(total)
```

**Explanation**

A generator expression produces one value at a time. It avoids creating a large list in memory.

## 9. Building Pagination with Iterators

**Production Scenario**

An API returns records page by page. You want to process records lazily instead of loading all pages.

**Example**

```python
class PageIterator:
    def __init__(self, pages):
        self.pages = pages
        self.page_index = 0
        self.item_index = 0

    def __iter__(self):
        return self

    def __next__(self):
        while self.page_index < len(self.pages):
            page = self.pages[self.page_index]

            if self.item_index < len(page):
                item = page[self.item_index]
                self.item_index += 1
                return item

            self.page_index += 1
            self.item_index = 0

        raise StopIteration


pages = [[1, 2], [3, 4], [5]]

for item in PageIterator(pages):
    print(item)
```

**Explanation**

The iterator returns one item at a time. This is useful for pagination, streaming, and large datasets.

## 10. Streaming Large Data with Generators

**Production Scenario**

A report job needs to process millions of rows without holding everything in memory.

**Example**

```python
def read_rows():
    for row_id in range(1, 6):
        yield {"id": row_id, "amount": row_id * 100}


for row in read_rows():
    print(row)
```

**Explanation**

Generators produce values lazily. They are useful for file processing, report generation, ETL, and batch jobs.

## 11. Building Generator Pipelines

**Production Scenario**

You need multiple processing steps: read rows, filter valid rows, transform them, then write output.

**Example**

```python
def read_rows():
    yield {"email": " A@Test.Com "}
    yield {"email": ""}
    yield {"email": "B@Test.Com"}


def filter_valid(rows):
    for row in rows:
        if row["email"].strip():
            yield row


def normalize_email(rows):
    for row in rows:
        yield row["email"].strip().lower()


pipeline = normalize_email(filter_valid(read_rows()))

for email in pipeline:
    print(email)
```

**Explanation**

Each step processes data lazily. This keeps memory usage low and makes each step testable.

## 12. Avoiding Generator Reuse Bugs

**Production Scenario**

A generator is consumed once, then another function tries to reuse it and gets no data.

**Example**

```python
numbers = (x for x in range(3))

print(list(numbers))
print(list(numbers))
```

Output:

```text
[0, 1, 2]
[]
```

**Explanation**

Generators are single-use iterators. If data must be reused, convert to a list or recreate the generator.

## 13. Using Closures for Configurable Behavior

**Production Scenario**

You need a small function with remembered configuration, but a class would be overkill.

**Example**

```python
def min_length_validator(min_length):
    def validate(value):
        return len(value) >= min_length

    return validate


validate_password = min_length_validator(8)

print(validate_password("abc"))
print(validate_password("strongpass"))
```

**Explanation**

The inner function remembers `min_length` from the enclosing scope. This is closure behavior.

## 14. Using Decorators for Retry Logic

**Production Scenario**

External API calls may fail temporarily. You want reusable retry behavior.

**Example**

```python
import functools


def retry(times):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            last_error = None

            for _ in range(times):
                try:
                    return func(*args, **kwargs)
                except TimeoutError as error:
                    last_error = error

            raise last_error

        return wrapper

    return decorator


@retry(times=3)
def call_service():
    raise TimeoutError("temporary failure")
```

**Explanation**

The decorator wraps the function and adds retry behavior without changing the original function body.

## 15. Preserving Function Metadata with `functools.wraps`

**Production Scenario**

A decorated function appears with the wrong name in logs, debugging, or documentation.

**Example**

```python
import functools


def log_call(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__}")
        return func(*args, **kwargs)

    return wrapper


@log_call
def process_payment():
    return "done"


print(process_payment.__name__)
```

**Explanation**

`functools.wraps` preserves the original function name, docstring, and metadata.

## 16. Serializing Data for Queue Messages

**Production Scenario**

A background worker receives a JSON payload from a queue.

**Example**

```python
import json

message = {
    "task_id": "task-101",
    "user_id": 5001,
    "action": "generate_report",
}

payload = json.dumps(message)
received_message = json.loads(payload)

print(received_message["action"])
```

**Explanation**

JSON is portable and safe for message transport. It is better than pickle for external or untrusted data.

## 17. Handling Datetime Serialization

**Production Scenario**

You need to serialize a timestamp in a JSON payload.

**Bad Example**

```python
import json
from datetime import datetime

payload = {"created_at": datetime.now()}

# json.dumps(payload)  # TypeError
```

**Better Example**

```python
import json
from datetime import datetime, timezone

payload = {
    "created_at": datetime.now(timezone.utc).isoformat()
}

print(json.dumps(payload))
```

**Explanation**

JSON does not know how to serialize `datetime` automatically. Convert datetime to a string format such as ISO 8601.

## 18. Avoiding Pickle for Untrusted Data

**Production Scenario**

A service receives serialized data from an external user or system.

**Bad Example**

```python
import pickle

# Never unpickle untrusted data
# data = pickle.loads(user_input)
```

**Explanation**

Pickle can execute code during deserialization. Use JSON for untrusted data. Use pickle only for trusted internal cases.

## 19. Using Context Managers for Resource Cleanup

**Production Scenario**

A file, lock, connection, or temporary resource must be cleaned up even if an exception occurs.

**Example**

```python
with open("report.txt", "w", encoding="utf-8") as file:
    file.write("Report generated")
```

**Explanation**

A context manager guarantees cleanup by calling `__exit__` after the block.

## 20. Creating Custom Context Managers

**Production Scenario**

You want to measure how long a code block takes.

**Example**

```python
from contextlib import contextmanager
from time import perf_counter


@contextmanager
def timer(label):
    start = perf_counter()
    try:
        yield
    finally:
        end = perf_counter()
        print(f"{label} took {end - start:.4f}s")


with timer("processing"):
    sum(range(1_000_000))
```

**Explanation**

`contextlib.contextmanager` lets you create a context manager using a generator.

## 21. Using Standard Library Before Third-Party Packages

**Production Scenario**

A developer adds a package for functionality already available in the standard library.

**Example**

```python
from pathlib import Path
from uuid import uuid4
from secrets import token_urlsafe

file_path = Path("reports") / "daily.txt"
request_id = str(uuid4())
secure_token = token_urlsafe(32)

print(file_path, request_id, secure_token)
```

**Explanation**

The standard library is stable, well-tested, and avoids unnecessary dependencies.

## 22. Using `secrets` Instead of `random` for Tokens

**Production Scenario**

You need to generate password reset tokens or API keys.

**Bad Example**

```python
import random

token = random.randint(100000, 999999)
```

**Better Example**

```python
import secrets

token = secrets.token_urlsafe(32)

print(token)
```

**Explanation**

`random` is not suitable for security-sensitive values. Use `secrets` for tokens.

## 23. Using Logging Instead of `print`

**Production Scenario**

Production services need structured, configurable logs.

**Example**

```python
import logging

logger = logging.getLogger(__name__)

try:
    int("abc")
except ValueError:
    logger.exception("Failed to parse integer")
```

**Explanation**

Logging supports levels, formatting, handlers, and traceback capture. `print` is not enough for production observability.

## 24. Testing Generators

**Production Scenario**

You need to verify that a generator produces the correct sequence.

**Example**

```python
def generate_ids():
    yield 1
    yield 2
    yield 3


def test_generate_ids():
    assert list(generate_ids()) == [1, 2, 3]
```

**Explanation**

For small generator tests, converting to a list is simple. For large/infinite generators, test only a limited number of values.

## 25. Testing Decorators

**Production Scenario**

You need to ensure a decorator preserves behavior while adding extra logic.

**Example**

```python
import functools


def uppercase_result(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs).upper()

    return wrapper


@uppercase_result
def greet():
    return "hello"


def test_uppercase_result():
    assert greet() == "HELLO"
    assert greet.__name__ == "greet"
```

**Explanation**

Decorator tests should verify both behavior and metadata preservation.

## 26. Testing Context Managers

**Production Scenario**

You need to verify that a resource is cleaned up after use.

**Example**

```python
from contextlib import contextmanager


@contextmanager
def managed_state(state):
    state["opened"] = True
    try:
        yield state
    finally:
        state["opened"] = False


def test_managed_state():
    state = {}

    with managed_state(state):
        assert state["opened"] is True

    assert state["opened"] is False
```

**Explanation**

Context manager tests should verify setup and cleanup behavior.

## 27. Using Monkeypatch for Test Isolation

**Production Scenario**

A function reads an environment variable. Tests should not depend on the real machine environment.

**Example**

```python
import os


def get_environment():
    return os.environ.get("APP_ENV", "local")


def test_get_environment(monkeypatch):
    monkeypatch.setenv("APP_ENV", "test")

    assert get_environment() == "test"
```

**Explanation**

`monkeypatch` safely modifies environment variables, attributes, or functions during a test and restores them afterward.

## 28. Avoiding Flaky Tests

**Production Scenario**

A test sometimes passes and sometimes fails because it depends on time, random values, external services, or shared state.

**Bad Example**

```python
import random


def test_random_value():
    assert random.randint(1, 10) == 5
```

**Better Example**

```python
def get_discount(user_type):
    if user_type == "premium":
        return 20
    return 0


def test_get_discount():
    assert get_discount("premium") == 20
```

**Explanation**

Good tests should be deterministic, isolated, and independent of external systems.

## 29. Designing Backward-Compatible Payloads

**Production Scenario**

Old workers and new workers may run at the same time during deployment. Payloads should not break old consumers.

**Example**

```python
payload_v1 = {
    "user_id": 101,
    "action": "send_email",
}

payload_v2 = {
    "user_id": 101,
    "action": "send_email",
    "priority": "high",
}


def process_payload(payload):
    priority = payload.get("priority", "normal")
    return priority
```

**Explanation**

Use optional fields and defaults when evolving message schemas. Avoid breaking changes without versioning.

## 30. Combining Intermediate Python Concepts in Production Code

**Production Scenario**

A report processor needs lazy processing, serialization, context management, and testable design.

**Example**

```python
import json
from pathlib import Path


def read_lines(path: Path):
    with path.open("r", encoding="utf-8") as file:
        for line in file:
            cleaned = line.strip()
            if cleaned:
                yield cleaned


def to_json_records(lines):
    for line in lines:
        yield json.dumps({"value": line})


def write_records(input_path: Path, output_path: Path):
    records = to_json_records(read_lines(input_path))

    with output_path.open("w", encoding="utf-8") as file:
        for record in records:
            file.write(record + "\n")
```

**Explanation**

This example combines generators, context managers, JSON serialization, `pathlib`, and clean function design.

## Interview Follow-ups

## 1. What is object identity in Python?

Object identity is the unique identity of an object in memory during its lifetime.

```python
a = [1, 2]
b = a

print(id(a))
print(id(b))
print(a is b)
```

Both variables point to the same object.

## 2. What is the difference between identity, type, and value?

Every Python object has identity, type, and value.

```python
x = [1, 2, 3]

print(id(x))      # identity
print(type(x))    # type
print(x)          # value
```

Identity tells which object it is. Type tells what kind of object it is. Value is the data stored in the object.

## 3. What is the difference between `is` and `==`?

`is` checks identity. `==` checks value equality.

```python
a = [1, 2]
b = [1, 2]

print(a == b)  # True
print(a is b)  # False
```

Use `is` for `None` checks. Use `==` for business-value comparison.

## 4. What is variable binding?

Variable binding means a name points to an object.

```python
x = [1, 2, 3]
y = x

y.append(4)

print(x)
```

`x` and `y` are names bound to the same list object.

## 5. What is mutation?

Mutation means changing an existing object without creating a new object.

```python
items = [1, 2]
items.append(3)

print(items)
```

The same list object is modified.

## 6. What is rebinding?

Rebinding means making a variable name point to a different object.

```python
items = [1, 2]
items = [10, 20]

print(items)
```

The variable now points to a new list object.

## 7. What is aliasing?

Aliasing happens when multiple names point to the same object.

```python
a = {"count": 1}
b = a

b["count"] += 1

print(a)
```

Both `a` and `b` reference the same dictionary.

## 8. What is shallow copy?

A shallow copy creates a new outer object but keeps references to nested objects.

```python
import copy

a = [[1, 2], [3, 4]]
b = copy.copy(a)

b[0].append(99)

print(a)
```

The outer list is copied, but nested lists are shared.

## 9. What is deep copy?

A deep copy recursively copies nested objects.

```python
import copy

a = [[1, 2], [3, 4]]
b = copy.deepcopy(a)

b[0].append(99)

print(a)
print(b)
```

Nested objects are copied independently.

## 10. When should deep copy be avoided?

Avoid deep copy for large objects unless necessary.

```python
import copy

large_payload = {"items": list(range(1_000_000))}

# This can be expensive
copied_payload = copy.deepcopy(large_payload)
```

Deep copy can increase CPU and memory usage.

## 11. Is Python pass-by-value or pass-by-reference?

Python uses object reference passing, also called pass-by-assignment.

```python
def modify(items):
    items.append(4)


numbers = [1, 2, 3]
modify(numbers)

print(numbers)
```

The reference to the object is passed. Mutating the object affects the caller.

## 12. What is stored on the stack and heap in Python?

Conceptually, function frames and local references are on the call stack. Objects live on the heap.

```python
def func():
    x = [1, 2, 3]
    return x
```

`x` is a local name in a function frame. The list object lives on the heap.

## 13. What is a function frame?

A function frame stores execution state for a function call.

```python
def add(a, b):
    result = a + b
    return result
```

When `add()` is called, Python creates a frame containing local variables like `a`, `b`, and `result`.

## 14. What does `del` do?

`del` removes a name/reference. It does not directly destroy the object if other references still exist.

```python
a = [1, 2]
b = a

del a

print(b)
```

The list still exists because `b` references it.

## 15. Can Python have memory leaks?

Yes. Objects can stay alive if references are still held.

```python
cache = []

def store(data):
    cache.append(data)
```

If `cache` grows forever, memory usage grows forever.

## 16. What is a list comprehension?

A list comprehension builds a list using compact syntax.

```python
squares = [x * x for x in range(5)]

print(squares)
```

It is useful for simple mapping and filtering.

## 17. What is a dict comprehension?

A dict comprehension builds a dictionary.

```python
users = ["A", "B", "C"]

user_map = {index: name for index, name in enumerate(users)}

print(user_map)
```

## 18. What is a generator expression?

A generator expression creates values lazily.

```python
numbers = (x * x for x in range(5))

print(next(numbers))
print(next(numbers))
```

It does not create the full list upfront.

## 19. List comprehension vs generator expression?

List comprehension creates a full list immediately.

```python
items = [x * x for x in range(5)]
```

Generator expression produces values lazily.

```python
items = (x * x for x in range(5))
```

Use generator expressions when you do not need all values at once.

## 20. What is an iterable?

An iterable is an object that can return an iterator.

```python
items = [1, 2, 3]

iterator = iter(items)

print(next(iterator))
```

Lists, tuples, dicts, sets, strings, and files are iterable.

## 21. What is an iterator?

An iterator is an object that implements `__iter__()` and `__next__()`.

```python
iterator = iter([1, 2, 3])

print(next(iterator))
print(next(iterator))
```

It produces values one at a time.

## 22. Difference between iterable and iterator?

An iterable can produce an iterator. An iterator produces values using `next()`.

```python
items = [1, 2, 3]

print(iter(items) is items)

iterator = iter(items)

print(iter(iterator) is iterator)
```

A list is iterable but not an iterator. A list iterator is an iterator.

## 23. How does a `for` loop work internally?

A `for` loop calls `iter()` and then repeatedly calls `next()` until `StopIteration`.

```python
items = [1, 2, 3]

iterator = iter(items)

while True:
    try:
        item = next(iterator)
        print(item)
    except StopIteration:
        break
```

This is the internal idea behind a `for` loop.

## 24. What is `StopIteration`?

`StopIteration` signals that an iterator has no more values.

```python
iterator = iter([1])

print(next(iterator))
# print(next(iterator))  # raises StopIteration
```

`for` loops handle this automatically.

## 25. Can an iterator be reused after exhaustion?

No. Once an iterator is exhausted, it does not restart automatically.

```python
iterator = iter([1, 2])

print(list(iterator))
print(list(iterator))
```

Output:

```text
[1, 2]
[]
```

## 26. What is a generator?

A generator is a special iterator created using a function with `yield`.

```python
def numbers():
    yield 1
    yield 2


gen = numbers()

print(next(gen))
print(next(gen))
```

## 27. What is the difference between `yield` and `return`?

`return` ends a function. `yield` pauses a function and can resume later.

```python
def generate():
    yield 1
    yield 2
    return
```

A generator remembers its state between calls.

## 28. Why are generators memory efficient?

Generators produce one value at a time.

```python
def read_rows():
    for i in range(1_000_000):
        yield i
```

They avoid storing all values in memory.

## 29. What is `yield from`?

`yield from` delegates yielding to another iterable or generator.

```python
def numbers():
    yield from [1, 2, 3]


print(list(numbers()))
```

It simplifies nested generator code.

## 30. What are `send()`, `throw()`, and `close()` in generators?

These methods control generators externally.

```python
def echo():
    value = yield "ready"
    yield value


gen = echo()

print(next(gen))
print(gen.send("hello"))
```

`send()` sends a value into the generator. `throw()` raises an exception inside it. `close()` stops it.

## 31. What is a closure?

A closure is a function that remembers variables from its enclosing scope.

```python
def outer(name):
    def inner():
        return f"Hello {name}"

    return inner


greet = outer("Subrata")

print(greet())
```

The inner function remembers `name`.

## 32. What is a free variable?

A free variable is used inside a function but defined in an enclosing scope.

```python
def outer():
    message = "hello"

    def inner():
        return message

    return inner
```

`message` is a free variable for `inner`.

## 33. Why is `nonlocal` used?

`nonlocal` lets an inner function modify a variable from an enclosing scope.

```python
def counter():
    count = 0

    def increment():
        nonlocal count
        count += 1
        return count

    return increment


c = counter()

print(c())
print(c())
```

## 34. Closure vs class?

Closures are good for small stateful behavior. Classes are better when state and behavior grow.

Closure:

```python
def multiplier(factor):
    def multiply(value):
        return value * factor

    return multiply
```

Class:

```python
class Multiplier:
    def __init__(self, factor):
        self.factor = factor

    def multiply(self, value):
        return value * self.factor
```

## 35. What is a decorator?

A decorator is a function that takes another function and returns a modified function.

```python
def decorator(func):
    def wrapper():
        print("Before")
        func()
        print("After")

    return wrapper


@decorator
def hello():
    print("Hello")


hello()
```

## 36. How does a decorator work internally?

This:

```python
@decorator
def hello():
    print("Hello")
```

Is equivalent to:

```python
def hello():
    print("Hello")

hello = decorator(hello)
```

The original function name is rebound to the wrapper.

## 37. Why should we use `functools.wraps`?

Without `wraps`, the decorated function loses metadata.

```python
import functools


def decorator(func):
    @functools.wraps(func)
    def wrapper():
        return func()

    return wrapper
```

`wraps` preserves function name, docstring, and metadata.

## 38. What is `functools.lru_cache`?

`lru_cache` caches function results.

```python
from functools import lru_cache


@lru_cache(maxsize=128)
def square(n):
    print("calculating")
    return n * n


print(square(4))
print(square(4))
```

The second call uses cache.

## 39. When should `lru_cache` not be used?

Avoid `lru_cache` when:

```text
function has side effects
function depends on changing external state
arguments are unhashable
cached data may become stale
memory usage can grow too much
```

Example bad use:

```python
from functools import lru_cache


@lru_cache
def get_current_user_permissions(user_id):
    # permissions may change, stale cache risk
    return ["read"]
```

## 40. What is serialization?

Serialization converts Python data into a storable or transferable format.

```python
import json

data = {"user_id": 101}

payload = json.dumps(data)

print(payload)
```

## 41. What is deserialization?

Deserialization converts stored/transferred data back into Python objects.

```python
import json

payload = '{"user_id": 101}'

data = json.loads(payload)

print(data["user_id"])
```

## 42. JSON vs pickle?

JSON is text-based, portable, and safer for external data.

Pickle is Python-specific and can serialize more Python objects, but it is unsafe for untrusted input.

```python
import json

data = {"id": 1}
payload = json.dumps(data)
print(json.loads(payload))
```

Use JSON for APIs, queues, configs, and external messages.

## 43. Why is pickle unsafe?

Pickle can execute code during deserialization.

```python
import pickle

# Never do this with untrusted data:
# obj = pickle.loads(user_input)
```

Use JSON for untrusted data.

## 44. How do you serialize datetime?

Convert datetime to a string, usually ISO format.

```python
import json
from datetime import datetime, timezone

data = {
    "created_at": datetime.now(timezone.utc).isoformat()
}

print(json.dumps(data))
```

## 45. What is schema evolution?

Schema evolution means changing payload structure over time without breaking old producers or consumers.

```python
payload = {
    "user_id": 101,
    "action": "send_email",
    "priority": "high",
}

priority = payload.get("priority", "normal")
```

Use optional fields, defaults, and versioning.

## 46. What is a context manager?

A context manager controls setup and cleanup around a block of code.

```python
with open("file.txt", "w", encoding="utf-8") as file:
    file.write("hello")
```

The file is automatically closed after the block.

## 47. How does `with` work internally?

`with` calls `__enter__()` before the block and `__exit__()` after the block.

```python
class Managed:
    def __enter__(self):
        print("enter")
        return self

    def __exit__(self, exc_type, exc_value, traceback):
        print("exit")


with Managed():
    print("inside")
```

## 48. Can a context manager suppress exceptions?

Yes. If `__exit__` returns `True`, the exception is suppressed.

```python
class SuppressValueError:
    def __enter__(self):
        return self

    def __exit__(self, exc_type, exc_value, traceback):
        return exc_type is ValueError


with SuppressValueError():
    raise ValueError("hidden")

print("continued")
```

Use this carefully because it can hide bugs.

## 49. Class-based vs generator-based context manager?

Class-based:

```python
class Timer:
    def __enter__(self):
        print("start")

    def __exit__(self, exc_type, exc_value, traceback):
        print("end")
```

Generator-based:

```python
from contextlib import contextmanager


@contextmanager
def timer():
    print("start")
    try:
        yield
    finally:
        print("end")
```

Use class-based when logic is complex. Use generator-based for simple setup/cleanup.

## 50. Why use standard library before third-party packages?

The standard library is built-in, stable, secure, and available without extra installation.

```python
from pathlib import Path
from collections import Counter
from secrets import token_urlsafe

print(Path("data") / "file.txt")
print(Counter(["a", "b", "a"]))
print(token_urlsafe(16))
```

Avoid unnecessary dependencies when Python already provides the feature.

## 51. What is the difference between `random` and `secrets`?

`random` is for simulations and non-security use. `secrets` is for security-sensitive tokens.

```python
import secrets

token = secrets.token_urlsafe(32)

print(token)
```

Use `secrets` for password reset links, API keys, and verification tokens.

## 52. Why should datetime be timezone-aware in production?

Naive datetimes can cause bugs across regions, servers, and daylight saving changes.

```python
from datetime import datetime, timezone

now = datetime.now(timezone.utc)

print(now)
```

Use timezone-aware UTC timestamps for logs, reports, and distributed systems.

## 53. Why use `pathlib` instead of manual path strings?

`pathlib` is cleaner and cross-platform.

```python
from pathlib import Path

path = Path("reports") / "daily.csv"

print(path.exists())
```

It avoids manual string concatenation and OS-specific path issues.

## 54. Why should `print` not be used for production logging?

`print` has no log levels, handlers, structured context, or traceback support.

```python
import logging

logger = logging.getLogger(__name__)

logger.info("Report started")
logger.error("Report failed")
```

Use logging for production observability.

## 55. Why is `subprocess(..., shell=True)` risky?

`shell=True` can allow shell injection if user input is included.

Bad:

```python
import subprocess

filename = "report.txt"
subprocess.run(f"cat {filename}", shell=True)
```

Better:

```python
import subprocess

subprocess.run(["cat", "report.txt"], check=True)
```

Pass command arguments as a list and avoid shell execution when possible.

## 56. What does the `dis` module show?

`dis` shows Python bytecode.

```python
import dis


def add(a, b):
    return a + b


dis.dis(add)
```

It helps understand how Python executes code internally.

## 57. What is the `inspect` module used for?

`inspect` helps introspect Python objects.

```python
import inspect


def greet(name: str) -> str:
    return f"Hello {name}"


print(inspect.signature(greet))
```

It is useful for debugging, decorators, frameworks, and tooling.

## 58. What is the `ast` module used for?

`ast` parses Python source code into an Abstract Syntax Tree.

```python
import ast

tree = ast.parse("x = 1 + 2")

print(ast.dump(tree, indent=2))
```

It is useful for static analysis, code transformation, linters, and advanced tooling.

## 59. How do PyTest fixtures help organize tests?

Fixtures provide reusable setup for tests.

```python
import pytest


@pytest.fixture
def user():
    return {"name": "Subrata", "active": True}


def test_user_active(user):
    assert user["active"] is True
```

Fixtures reduce duplication and make tests cleaner.

## 60. What is parametrization in PyTest?

Parametrization runs the same test with multiple inputs.

```python
import pytest


@pytest.mark.parametrize(
    "value, expected",
    [
        ("YES", True),
        ("NO", False),
    ],
)
def test_parse_bool(value, expected):
    assert (value == "YES") is expected
```

It is useful for edge cases and input combinations.

## 61. What is `monkeypatch` used for?

`monkeypatch` temporarily changes environment variables, attributes, or functions during tests.

```python
import os


def get_env():
    return os.environ.get("APP_ENV", "local")


def test_get_env(monkeypatch):
    monkeypatch.setenv("APP_ENV", "test")

    assert get_env() == "test"
```

It restores changes after the test.

## 62. How do you test serialization and deserialization logic?

Test both conversion directions and edge cases.

```python
import json


def serialize_user(user):
    return json.dumps(user)


def deserialize_user(payload):
    return json.loads(payload)


def test_user_serialization():
    user = {"id": 1, "name": "Subrata"}

    payload = serialize_user(user)

    assert deserialize_user(payload) == user
```

## 63. How do you test a context manager?

Check setup and cleanup.

```python
from contextlib import contextmanager


@contextmanager
def managed_flag(state):
    state["open"] = True
    try:
        yield
    finally:
        state["open"] = False


def test_managed_flag():
    state = {}

    with managed_flag(state):
        assert state["open"] is True

    assert state["open"] is False
```

## 64. What makes a test flaky?

A flaky test passes sometimes and fails sometimes without code changes.

Common causes:

```text
real time
randomness
network calls
shared state
test order dependency
race conditions
external services
```

Fix by making tests deterministic and isolated.

## 65. How would you debug a memory issue caused by references?

First check which objects are still referenced.

```python
import sys

items = []
print(sys.getrefcount(items))
```

Debugging checklist:

```text
Check global lists/dicts
Check caches
Check closures
Check long-lived objects
Check circular references
Use tracemalloc in deeper debugging
```

## Phase 2 Most Important Interview Areas

1. Object identity vs equality

2. Mutation vs rebinding

3. Shallow copy vs deep copy

4. Object references and shared mutable state

5. Stack, heap, frames, and object lifetime

6. Iterable vs iterator

7. How `for` loop works internally

8. Generator vs iterator vs list

9. `yield`, lazy evaluation, and generator exhaustion

10. Closures and free variables

11. Decorators and `functools.wraps`

12. Serialization, JSON, pickle, and security risks

13. Context managers and `with` internals

14. Standard library production usage

15. PyTest fixtures, parametrization, monkeypatching, and stable test design
