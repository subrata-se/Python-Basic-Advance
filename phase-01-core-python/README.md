# Phase 1: Core Python

[Back to main roadmap](../README.md)

This phase builds the base of Python. Treat it as learning how to read, write, run, and test everyday Python programs with confidence before moving into object behavior and internals.

By the end of this phase, you should be comfortable with Python execution, basic data types, control flow, functions, strings, collections, exceptions, files, and testing fundamentals.

## Modules Roadmap

| Module | Context |
|--------|---------|
| [Module 1: Python Runtime](module-01-python-runtime/README.md) | Understand how Python programs run through scripts, modules, the REPL, virtual environments, dependency management, and project setup. |
| [Module 2: CPython Basics](module-02-cpython-basics/README.md) | Understand how CPython compiles source code into bytecode, creates `.pyc` files, manages execution frames, and runs code through the Python Virtual Machine. |
| [Module 3: Data Types](module-03-data-types/README.md) | Understand how Python represents numbers, text, booleans, collections, binary data, missing values, mutability, and type conversion. |
| [Module 4: Control Flow](module-04-control-flow/README.md) | Understand how Python controls execution using conditions, loops, branching, early exits, guard clauses, and pattern matching. |
| [Module 5: Functions](module-05-functions/README.md) | Understand how Python functions accept arguments, manage scope, return values, handle defaults, support recursion, and organize reusable logic. |
| [Module 6: Strings and Text Processing](module-06-strings/README.md) | Understand how Python handles immutable text, Unicode, UTF-8, formatting, encoding, decoding, regex, and common string operations. |
| [Module 7: Collections](module-07-collections/README.md) | Understand how lists, tuples, dictionaries, sets, queues, heaps, counters, and other collections store, organize, and retrieve data efficiently. |
| [Module 8: Exception Handling](module-08-exception-handling/README.md) | Understand how Python represents failures, propagates exceptions, preserves tracebacks, classifies retryable errors, and controls recovery paths. |
| [Module 9: File Handling](module-09-file-handling/README.md) | Understand how Python reads, writes, streams, encodes, decodes, and safely closes text, binary, CSV, JSON, and temporary files. |
| [Module 10: Testing Fundamentals](module-10-testing-fundamentals/README.md) | Understand how to verify Core Python behavior using `unittest`, PyTest, assertions, fixtures, parametrized tests, exception tests, and file-handling tests. |
## Production Scenarios

## 1. Clean Project Structure and Dependency Isolation

**Production Scenario**

In production, a Python service should not depend on globally installed packages. Each project should have its own virtual environment and dependency file.

**Example**

```bash
python -m venv venv
source venv/bin/activate
pip install requests
pip freeze > requirements.txt
```

**Explanation**

A virtual environment isolates dependencies for one project. Without it, one service may break because another service upgraded a shared package.

## 2. Correct Script Entry Point Using `__name__ == "__main__"`

**Production Scenario**

A Python file may be imported as a module or executed directly as a script. Executable code should not run during import.

**Example**

```python
def generate_report():
    print("Generating report...")


if __name__ == "__main__":
    generate_report()
```

**Explanation**

When this file is imported, `generate_report()` will not run automatically. This keeps reusable code separate from script execution logic.

## 3. Choosing `dict` for Fast Lookup

**Production Scenario**

You need to check whether a user ID, transaction ID, or feature flag exists in previously loaded data.

**Example**

```python
users = {
    101: "Subrata",
    102: "Rahul",
    103: "Amit",
}

user_id = 102

if user_id in users:
    print(users[user_id])
```

**Explanation**

Dictionary lookup is average `O(1)`, so it is much faster than scanning a list when the data grows large.

## 4. Choosing `set` for Deduplication

**Production Scenario**

You receive duplicate email IDs, user IDs, tags, permissions, or event IDs and need unique values.

**Example**

```python
emails = [
    "a@test.com",
    "b@test.com",
    "a@test.com",
    "c@test.com",
]

unique_emails = set(emails)

print(unique_emails)
```

**Explanation**

A `set` automatically removes duplicates and gives average `O(1)` membership checking.

## 5. Using `Decimal` Instead of `float` for Money

**Production Scenario**

For billing, wallet, pricing, tax, discount, or payment calculations, `float` can create precision bugs.

**Example**

```python
from decimal import Decimal

price = Decimal("0.10")
tax = Decimal("0.20")

total = price + tax

print(total)  # 0.30
```

**Bad Example**

```python
print(0.10 + 0.20)  # 0.30000000000000004
```

**Explanation**

`float` is binary floating-point and cannot represent many decimal values exactly. `Decimal` should be used for financial calculations.

## 6. Avoiding Truthy/Falsy Bugs

**Production Scenario**

A value like `0` may be valid, but a simple falsy check may treat it as missing.

**Bad Example**

```python
age = 0

if not age:
    print("Age is missing")
```

**Better Example**

```python
age = 0

if age is None:
    print("Age is missing")
else:
    print("Age is provided")
```

**Explanation**

`0`, `False`, `""`, `[]`, `{}`, and `None` are all falsy. Use `is None` when you specifically want to check missing values.

## 7. Using `is None` and `==` Correctly

**Production Scenario**

Use `is None` for missing-value checks and `==` for value comparison.

**Example**

```python
status = None

if status is None:
    print("Status not available")
```

```python
payment_status = "SUCCESS"

if payment_status == "SUCCESS":
    print("Payment completed")
```

**Explanation**

`is` checks identity. `==` checks value equality. For `None`, use `is None` because `None` is a singleton.

## 8. Writing Clean Business Logic with Guard Clauses

**Production Scenario**

Avoid deeply nested validation code in services.

**Bad Example**

```python
def process_payment(user, amount):
    if user:
        if user.get("active"):
            if amount > 0:
                return "Payment processed"
            return "Invalid amount"
        return "Inactive user"
    return "User missing"
```

**Better Example**

```python
def process_payment(user, amount):
    if not user:
        return "User missing"

    if not user.get("active"):
        return "Inactive user"

    if amount <= 0:
        return "Invalid amount"

    return "Payment processed"
```

**Explanation**

Guard clauses make code easier to read, test, debug, and review.

## 9. Using `match-case` for Status or Event Handling

**Production Scenario**

When handling known statuses, event types, command types, task types, or message types, `match-case` can be cleaner than long `if-elif` chains.

**Example**

```python
def handle_task_status(status):
    match status:
        case "PENDING":
            return "Task is waiting"
        case "RUNNING":
            return "Task is in progress"
        case "SUCCESS":
            return "Task completed"
        case "FAILED":
            return "Task failed"
        case _:
            return "Unknown status"
```

**Explanation**

`match-case` improves readability when there are multiple known branches.

## 10. Breaking Logic into Small Reusable Functions

**Production Scenario**

Business logic becomes easier to test and maintain when split into small functions.

**Example**

```python
def is_valid_amount(amount):
    return amount > 0


def calculate_final_amount(amount, discount):
    return amount - discount


def process_order(amount, discount):
    if not is_valid_amount(amount):
        return "Invalid amount"

    final_amount = calculate_final_amount(amount, discount)
    return final_amount
```

**Explanation**

Small functions improve readability, testing, debugging, reuse, and code review quality.

## 11. Avoiding Mutable Default Arguments

**Production Scenario**

Using a list or dictionary as a default argument can accidentally share state across function calls.

**Bad Example**

```python
def add_item(item, items=[]):
    items.append(item)
    return items


print(add_item("A"))  # ['A']
print(add_item("B"))  # ['A', 'B']
```

**Better Example**

```python
def add_item(item, items=None):
    if items is None:
        items = []

    items.append(item)
    return items


print(add_item("A"))  # ['A']
print(add_item("B"))  # ['B']
```

**Explanation**

Default arguments are evaluated once when the function is defined, not every time the function is called.

## 12. Writing Pure Functions for Business Calculations

**Production Scenario**

Pure functions are useful for calculations because they are predictable and easy to test.

**Example**

```python
def calculate_discounted_price(price, discount):
    return price - discount


print(calculate_discounted_price(100, 20))  # 80
```

**Explanation**

A pure function returns the same output for the same input and does not modify external state.

## 13. Processing User Input Safely

**Production Scenario**

User input often contains extra spaces, inconsistent casing, or unwanted characters.

**Example**

```python
email = "  Subrata@Example.Com  "

clean_email = email.strip().lower()

print(clean_email)  # subrata@example.com
```

**Explanation**

String cleanup is important before validation, storage, search, comparison, authentication, or deduplication logic.

## 14. Handling Unicode and UTF-8 Correctly

**Production Scenario**

Applications may process names, resumes, documents, or messages in different languages.

**Example**

```python
text = "Subrata Maity বাংলা"

encoded = text.encode("utf-8")
decoded = encoded.decode("utf-8")

print(decoded)
```

**Explanation**

`str` is text. `bytes` is binary data. Encoding converts `str` to `bytes`. Decoding converts `bytes` to `str`.

## 15. Using Regex Only When Pattern Matching Is Needed

**Production Scenario**

Regex is useful for extracting structured fields from logs or text.

**Example**

```python
import re

log = "2026-07-05 ERROR user_id=101 payment failed"

match = re.search(r"user_id=(\d+)", log)

if match:
    print(match.group(1))  # 101
```

**Explanation**

Use regex for structured extraction. For simple cleanup, prefer normal string methods because they are easier to read and maintain.

## 16. Catching Specific Exceptions

**Production Scenario**

Production code should not hide all errors using bare `except`.

**Bad Example**

```python
try:
    value = int("abc")
except:
    print("Something went wrong")
```

**Better Example**

```python
try:
    value = int("abc")
except ValueError as error:
    print(f"Invalid number: {error}")
```

**Explanation**

Catching specific exceptions helps you understand what failed and prevents hiding unrelated bugs.

## 17. Separating Retryable and Non-Retryable Errors

**Production Scenario**

Timeouts and temporary server errors may be retried, but validation errors should not be retried.

**Example**

```python
class RetryableError(Exception):
    pass


class NonRetryableError(Exception):
    pass


def process_request(status_code):
    if status_code >= 500:
        raise RetryableError("Server error, retry allowed")

    if status_code == 400:
        raise NonRetryableError("Bad request, do not retry")

    return "Success"
```

**Explanation**

Retrying every failure can create retry storms. Production systems should classify failures carefully.

## 18. Using Custom Exceptions for Domain Errors

**Production Scenario**

Custom exceptions make business failures clear and easier to handle.

**Example**

```python
class InvalidPaymentError(Exception):
    pass


def validate_payment(amount):
    if amount <= 0:
        raise InvalidPaymentError("Payment amount must be positive")

    return True
```

**Explanation**

Custom exceptions make code easier to understand, test, log, and handle at service boundaries.

## 19. Preserving Root Cause Using `raise from`

**Production Scenario**

You may want to convert a low-level error into a business error while keeping the original cause.

**Example**

```python
class ReportGenerationError(Exception):
    pass


def generate_report():
    try:
        int("abc")
    except ValueError as error:
        raise ReportGenerationError("Failed to generate report") from error
```

**Explanation**

`raise from` preserves the original exception chain, which is very useful for production debugging.

## 20. Reading Large Files Line by Line

**Production Scenario**

A large file should not be loaded fully into memory.

**Bad Example**

```python
with open("large_file.txt", "r") as file:
    data = file.read()
```

**Better Example**

```python
with open("large_file.txt", "r", encoding="utf-8") as file:
    for line in file:
        processed_line = line.strip()
```

**Explanation**

Line-by-line processing keeps memory usage low and is safer for large files.

## 21. Processing CSV Safely

**Production Scenario**

CSV files are common in reports, imports, exports, billing, and analytics.

**Example**

```python
import csv

with open("users.csv", "r", encoding="utf-8") as file:
    reader = csv.DictReader(file)

    for row in reader:
        print(row["email"])
```

**Explanation**

`csv.DictReader` gives each row as a dictionary, making the code more readable than index-based access.

## 22. Processing JSON Safely

**Production Scenario**

JSON is commonly used for config files, structured output, and message payloads.

**Example**

```python
import json

payload = '{"user_id": 101, "active": true}'

data = json.loads(payload)

print(data["user_id"])
```

**Explanation**

`json.loads()` converts a JSON string into Python objects. `json.dumps()` converts Python objects into a JSON string.

## 23. Opening Binary Files Correctly

**Production Scenario**

Images, audio, PDFs, ZIP files, and uploads should be handled in binary mode.

**Example**

```python
with open("resume.pdf", "rb") as file:
    content = file.read()

print(type(content))  # bytes
```

**Explanation**

Binary mode returns `bytes`, not `str`. This is required for non-text files.

## 24. Using `with open()` to Avoid File Leaks

**Production Scenario**

Forgetting to close files can cause file descriptor leaks in long-running services.

**Example**

```python
with open("report.txt", "w", encoding="utf-8") as file:
    file.write("Report generated")
```

**Explanation**

`with open()` automatically closes the file even if an exception occurs.

## 25. Using `pathlib` for Clean Path Handling

**Production Scenario**

Path handling should be clean, readable, and platform-independent.

**Example**

```python
from pathlib import Path

base_dir = Path("reports")
file_path = base_dir / "daily_report.txt"

print(file_path)
```

**Explanation**

`pathlib` is more readable than manual string concatenation and works better across operating systems.

## 26. Using `tempfile` for Safe Temporary Files

**Production Scenario**

Temporary files are useful during report generation, export processing, or file transformation.

**Example**

```python
import tempfile

with tempfile.NamedTemporaryFile(mode="w+", delete=True) as temp:
    temp.write("temporary report data")
    temp.seek(0)
    print(temp.read())
```

**Explanation**

`tempfile` safely creates temporary files and can clean them up automatically.

## 27. Writing Production Utility Scripts

**Production Scenario**

Python is often used for log parsing, report generation, cleanup jobs, and one-time migrations.

**Example**

```python
def clean_user_ids(user_ids):
    return list(set(user_ids))


if __name__ == "__main__":
    ids = [101, 102, 101, 103]
    print(clean_user_ids(ids))
```

**Explanation**

Utility scripts should still be clean, reusable, testable, and safe to run in production.

## 28. Debugging Wrong Type Conversion

**Production Scenario**

External systems often send numbers and booleans as strings.

**Bad Example**

```python
is_active = "False"

if is_active:
    print("User is active")
```

**Better Example**

```python
def parse_bool(value):
    return value.lower() == "true"


is_active = parse_bool("False")

if is_active:
    print("User is active")
else:
    print("User is inactive")
```

**Explanation**

Non-empty strings are truthy in Python. `"False"` is truthy, so explicit conversion is required.

## 29. Writing Readable PEP 8-Friendly Python Code

**Production Scenario**

Readable code is easier to review, debug, and maintain.

**Example**

```python
def calculate_total_price(price, tax):
    total_price = price + tax
    return total_price
```

**Explanation**

Good naming, small functions, consistent formatting, and simple control flow improve team productivity.

## 30. Making Core Python Code Production-Safe

**Production Scenario**

Production-safe Python combines correct data types, clean functions, safe errors, efficient collections, and memory-safe file handling.

**Example**

```python
from decimal import Decimal


class InvalidAmountError(Exception):
    pass


def calculate_total(amount, tax):
    if amount is None:
        raise InvalidAmountError("Amount is required")

    amount = Decimal(str(amount))
    tax = Decimal(str(tax))

    return amount + tax


print(calculate_total("100.50", "18.25"))
```

**Explanation**

This example combines multiple Core Python ideas:

- custom exception
- `None` handling
- `Decimal`
- clean function
- explicit type conversion
- production-safe calculation

## Interview Follow-ups

## 1. What happens internally when you run a Python file?

When you run a Python file, Python first compiles source code into bytecode, then the Python Virtual Machine executes that bytecode.

```text
source code (.py)
→ parse source
→ build AST
→ compile to bytecode
→ execute bytecode in Python Virtual Machine
```

Example:

```python
# app.py
x = 10
y = 20
print(x + y)
```

Run:

```bash
python app.py
```

You can inspect bytecode:

```python
import dis

def add():
    x = 10
    y = 20
    return x + y

dis.dis(add)
```

Key point: Python is not directly executing raw text. It executes compiled bytecode.


## 2. Is Python interpreted or compiled?

Python is both compiled and interpreted.

It is compiled into bytecode first, then interpreted by the Python Virtual Machine.

```python
def greet(name):
    return f"Hello {name}"

print(greet("Subrata"))
```

Execution flow:

```text
.py source code
→ bytecode
→ interpreted by Python Virtual Machine
```

Interview answer:

```text
Python is compiled to bytecode and then interpreted by the Python Virtual Machine.
```


## 3. What is CPython?

CPython is the default and most widely used implementation of Python. It is written in C.

```python
import platform

print(platform.python_implementation())
```

Typical output:

```text
CPython
```

CPython is important because many Python internals, such as reference counting and the GIL, are CPython-specific.


## 4. What is Python bytecode?

Bytecode is a low-level instruction format generated from Python source code.

```python
import dis

def square(x):
    return x * x

dis.dis(square)
```

You may see instructions like:

```text
LOAD_FAST
BINARY_OP
RETURN_VALUE
```

Bytecode is executed by the Python Virtual Machine.


## 5. What are `.pyc` files and why does `__pycache__` exist?

`.pyc` files store compiled Python bytecode. Python stores them inside `__pycache__` to avoid recompiling unchanged modules repeatedly.

Example structure:

```text
__pycache__/
  utils.cpython-312.pyc
```

Important point:

```text
.pyc files improve import startup by reusing bytecode.
They do not make Python run like native compiled C code.
```


## 6. What is the difference between `python file.py` and `python -m module`?

`python file.py` executes a file directly.

`python -m module` executes a module using Python's module/package system.

Example package:

```text
myapp/
  __init__.py
  main.py
  utils.py
```

Run as file:

```bash
python myapp/main.py
```

Run as module:

```bash
python -m myapp.main
```

This matters when using package-relative imports:

```python
# myapp/main.py
from .utils import helper
```

`python -m myapp.main` keeps package context, so relative imports are more reliable.


## 7. Why do we use virtual environments?

Virtual environments isolate dependencies for each project.

Problem:

```text
Project A needs requests==2.28
Project B needs requests==2.31
```

Without isolation, dependency conflicts happen.

Create virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
pip install requests
```

Production value:

```text
Virtual environments make local, CI, and deployment dependencies predictable.
```


## 8. What is the purpose of `__name__ == "__main__"`?

It lets a file run code only when executed directly, not when imported.

```python
def main():
    print("Running app")

if __name__ == "__main__":
    main()
```

When run directly:

```bash
python app.py
```

`__name__` becomes:

```text
__main__
```

When imported:

```python
import app
```

`__name__` becomes:

```text
app
```

This prevents side effects during import.


## 9. What are Python's built-in data types?

Common built-in types:

```python
x = 10                  # int
price = 10.5            # float
active = True           # bool
name = "Subrata"        # str
items = [1, 2, 3]       # list
point = (10, 20)        # tuple
user = {"id": 1}        # dict
unique = {1, 2, 3}      # set
nothing = None          # NoneType
data = b"hello"         # bytes
```

Check type:

```python
print(type(x))
print(type(user))
```

Key point: every Python value is an object with identity, type, and value.


## 10. What is the difference between mutable and immutable objects?

Mutable objects can be changed after creation.

```python
items = [1, 2, 3]
items.append(4)
print(items)  # [1, 2, 3, 4]
```

Immutable objects cannot be changed after creation.

```python
name = "Subrata"
new_name = name + " Maity"

print(name)      # Subrata
print(new_name)  # Subrata Maity
```

Mutable examples:

```text
list, dict, set, bytearray
```

Immutable examples:

```text
int, float, bool, str, tuple, frozenset, bytes
```


## 11. Difference between list, tuple, set, and dict

```python
items = [1, 2, 3]              # list: ordered, mutable
point = (10, 20)               # tuple: ordered, immutable
unique_ids = {1, 2, 3}         # set: unique values
user = {"id": 1, "name": "A"} # dict: key-value mapping
```

Use cases:

```text
list  → ordered collection
tuple → fixed immutable group
set   → uniqueness and fast membership
dict  → key-value lookup
```

Example:

```python
blocked_users = {101, 102, 103}
print(102 in blocked_users)  # fast average O(1)
```


## 12. Why is dict lookup average O(1)?

Python dictionaries use a hash table internally.

```python
users = {
    1: "Alice",
    2: "Bob",
    3: "Charlie",
}

print(users[2])  # Bob
```

Internal idea:

```text
key → hash(key) → index → value
```

Average lookup is O(1), but worst case can degrade if many hash collisions occur.


## 13. Why is set membership average O(1)?

Sets also use hash tables.

```python
ids = {101, 102, 103}

print(102 in ids)  # average O(1)
```

Compared with list:

```python
ids_list = [101, 102, 103]
print(102 in ids_list)  # O(n)
```

A set is better when you frequently check whether a value exists.


## 14. Why is list insert at the beginning O(n)?

A Python list is backed by a dynamic array. Inserting at index `0` requires shifting all existing elements.

```python
items = [2, 3, 4]
items.insert(0, 1)
print(items)  # [1, 2, 3, 4]
```

Internal work:

```text
shift 2, 3, 4 to the right
insert 1 at index 0
```

Complexity: O(n)

For efficient front insertion, use `deque`:

```python
from collections import deque

q = deque([2, 3, 4])
q.appendleft(1)
print(q)
```


## 15. Why should float not be used for money calculations?

Floating-point arithmetic can have precision errors.

```python
print(0.1 + 0.2)
```

Output:

```text
0.30000000000000004
```

Use `Decimal` for money:

```python
from decimal import Decimal

total = Decimal("0.1") + Decimal("0.2")
print(total)  # 0.3
```

Production rule:

```text
Use Decimal for financial calculations.
```


## 16. What is Decimal and when should you use it?

`Decimal` gives exact decimal arithmetic.

```python
from decimal import Decimal

price = Decimal("10.50")
tax = Decimal("1.25")
print(price + tax)  # 11.75
```

Use it for:

```text
money
billing
tax
financial reporting
precise decimal calculations
```

Avoid:

```python
Decimal(0.1)
```

Prefer:

```python
Decimal("0.1")
```


## 17. What are truthy and falsy values?

Python values can behave as `True` or `False` in conditions.

Falsy values include:

```python
False
None
0
0.0
""
[]
{}
set()
()
```

Example:

```python
name = ""

if name:
    print("Name exists")
else:
    print("Name is empty")
```

Be careful when `0` is a valid value:

```python
age = 0

if not age:
    print("Missing or zero?")
```


## 18. What is the difference between `==` and `is`?

`==` checks value equality.

`is` checks object identity.

```python
a = [1, 2]
b = [1, 2]

print(a == b)  # True
print(a is b)  # False
```

Use `is` for identity checks, especially with `None`:

```python
value = None

if value is None:
    print("No value")
```


## 19. When should you use `is None` instead of `== None`?

Use `is None` because `None` is a singleton.

```python
value = None

if value is None:
    print("Missing")
```

Why not `== None`?

Objects can customize equality:

```python
class Weird:
    def __eq__(self, other):
        return True

x = Weird()

print(x == None)  # True
print(x is None)  # False
```

So `is None` is safer and more Pythonic.


## 20. How does `if/elif/else` work?

Python evaluates conditions from top to bottom. Once a condition matches, the remaining branches are skipped.

```python
score = 75

if score >= 90:
    print("Excellent")
elif score >= 60:
    print("Pass")
else:
    print("Fail")
```

Output:

```text
Pass
```


## 21. What is `for-else` in Python?

The `else` block runs only if the loop completes without `break`.

```python
numbers = [1, 3, 5]

for num in numbers:
    if num % 2 == 0:
        print("Even found")
        break
else:
    print("No even number found")
```

Output:

```text
No even number found
```

Use case: search and not-found handling.


## 22. What is `match-case` and when should it be used?

`match-case` is Python's structural pattern matching.

```python
status = "success"

match status:
    case "success":
        print("Payment successful")
    case "failed":
        print("Payment failed")
    case "pending":
        print("Payment pending")
    case _:
        print("Unknown status")
```

Use it for:

```text
status handling
event handling
command processing
structured branching
```

Avoid it when a simple `if` is clearer.


## 23. What are guard clauses and why are they useful?

Guard clauses return early for invalid cases and reduce nesting.

Without guard clauses:

```python
def process_user(user):
    if user:
        if user.get("active"):
            return "Processed"
    return "Invalid"
```

With guard clauses:

```python
def process_user(user):
    if not user:
        return "Invalid"

    if not user.get("active"):
        return "Inactive"

    return "Processed"
```

Benefits:

```text
less nesting
more readable
easier debugging
better production code
```


## 24. What is a function object in Python?

Functions are objects in Python.

```python
def greet(name):
    return f"Hello {name}"

print(type(greet))
```

You can assign a function to a variable:

```python
say_hello = greet
print(say_hello("Subrata"))
```

You can pass a function as an argument:

```python
def apply(func, value):
    return func(value)

print(apply(greet, "Subrata"))
```

This enables decorators, callbacks, and higher-order functions.


## 25. Difference between parameters and arguments

Parameters are names in the function definition.

Arguments are actual values passed during the function call.

```python
def greet(name):  # name is parameter
    return f"Hello {name}"

greet("Subrata")  # "Subrata" is argument
```

Simple rule:

```text
Parameter → definition
Argument  → call
```


## 26. What are `*args` and `**kwargs`?

`*args` collects extra positional arguments into a tuple.

`**kwargs` collects extra keyword arguments into a dictionary.

```python
def show(*args, **kwargs):
    print(args)
    print(kwargs)

show(1, 2, 3, name="Subrata", role="Lead")
```

Output:

```text
(1, 2, 3)
{'name': 'Subrata', 'role': 'Lead'}
```

Use cases:

```text
wrappers
decorators
flexible utilities
argument forwarding
```


## 27. What are keyword-only arguments?

Keyword-only arguments must be passed by name.

```python
def create_user(name, *, is_active=True):
    return {"name": name, "is_active": is_active}

print(create_user("Subrata", is_active=False))
```

This fails:

```python
# create_user("Subrata", False)
```

Benefit:

```text
Improves readability and avoids wrong positional argument usage.
```


## 28. What are positional-only arguments?

Positional-only arguments must be passed by position, not keyword.

```python
def divide(a, b, /):
    return a / b

print(divide(10, 2))
```

This fails:

```python
# divide(a=10, b=2)
```

The `/` marks arguments before it as positional-only.

Use case: library API design where parameter names should not become public contract.


## 29. What is the mutable default argument problem?

Default arguments are evaluated once when the function is defined.

Bad example:

```python
def add_item(item, items=[]):
    items.append(item)
    return items

print(add_item("a"))  # ['a']
print(add_item("b"))  # ['a', 'b']
```

Correct:

```python
def add_item(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items

print(add_item("a"))  # ['a']
print(add_item("b"))  # ['b']
```

Rule: do not use mutable objects as default values unless intentional.


## 30. What is LEGB rule?

LEGB is Python's variable lookup order.

```text
L → Local
E → Enclosing
G → Global
B → Built-in
```

Example:

```python
x = "global"

def outer():
    x = "enclosing"

    def inner():
        x = "local"
        print(x)

    inner()

outer()
```

Output:

```text
local
```

Python searches local scope first, then enclosing, then global, then built-ins.


## 31. Difference between `global` and `nonlocal`

`global` modifies a module-level variable.

```python
count = 0

def increment():
    global count
    count += 1

increment()
print(count)  # 1
```

`nonlocal` modifies a variable from an enclosing function.

```python
def outer():
    count = 0

    def inner():
        nonlocal count
        count += 1
        return count

    return inner

counter = outer()
print(counter())  # 1
print(counter())  # 2
```

Use both carefully because they modify external state.


## 32. Is Python pass-by-value or pass-by-reference?

Python uses object reference passing, also called pass-by-assignment.

Mutation affects shared mutable objects:

```python
def modify(items):
    items.append(4)

nums = [1, 2, 3]
modify(nums)
print(nums)  # [1, 2, 3, 4]
```

Rebinding does not affect caller variable:

```python
def reassign(items):
    items = [100, 200]

nums = [1, 2, 3]
reassign(nums)
print(nums)  # [1, 2, 3]
```

Best answer:

```text
Python passes object references by assignment.
```


## 33. What is recursion?

Recursion is when a function calls itself.

```python
def factorial(n):
    if n == 0:
        return 1
    return n * factorial(n - 1)

print(factorial(5))  # 120
```

A recursive function needs:

```text
base case
recursive case
progress toward base case
```

Without a base case, Python raises `RecursionError`.


## 34. Does Python support tail-call optimization?

No. Python does not optimize tail recursion.

```python
def countdown(n):
    if n == 0:
        return
    return countdown(n - 1)
```

Even though the recursive call is last, Python still creates a new frame for every call.

For large repetition, prefer loops:

```python
def countdown_iter(n):
    while n > 0:
        n -= 1
```


## 35. What is a pure function?

A pure function:

```text
returns the same output for the same input
has no side effects
```

Example:

```python
def add(a, b):
    return a + b
```

Not pure:

```python
total = 0

def add_to_total(x):
    global total
    total += x
    return total
```

Pure functions are easier to test, debug, and reuse.


## 36. What is a side effect?

A side effect is when a function changes something outside itself.

Examples:

```text
modifying global state
writing to file
printing
updating database
calling external API
modifying input list
```

Example:

```python
def add_item(items, item):
    items.append(item)  # side effect
```

Side effects are not always bad, but they should be controlled and isolated.


## 37. Why are strings immutable?

Strings are immutable for safety, performance, and hashability.

```python
name = "Subrata"
# name[0] = "A"  # TypeError
```

Because strings are immutable, they can be dictionary keys:

```python
user = {"name": "Subrata"}
```

String operations create new strings:

```python
s = "hello"
s2 = s.upper()

print(s)   # hello
print(s2)  # HELLO
```


## 38. Difference between `str` and `bytes`

`str` represents text.

`bytes` represents raw binary data.

```python
text = "hello"
data = b"hello"

print(type(text))  # <class 'str'>
print(type(data))  # <class 'bytes'>
```

Convert:

```python
encoded = text.encode("utf-8")
decoded = encoded.decode("utf-8")

print(encoded)
print(decoded)
```

Use `str` for text and `bytes` for binary data.


## 39. What is Unicode?

Unicode is a standard for representing characters from many languages and symbols.

```python
text = "বাংলা Hindi English 😊"
print(text)
```

Python 3 strings are Unicode by default.

Unicode matters because production systems handle users from different languages and regions.


## 40. What is UTF-8?

UTF-8 is an encoding format for storing/transmitting Unicode text as bytes.

```python
text = "বাংলা"

encoded = text.encode("utf-8")
print(encoded)

decoded = encoded.decode("utf-8")
print(decoded)
```

Simple distinction:

```text
Unicode → character standard
UTF-8   → byte encoding format
```


## 41. What is encoding and decoding?

Encoding converts `str` to `bytes`.

Decoding converts `bytes` to `str`.

```python
text = "hello"

encoded = text.encode("utf-8")
print(encoded)  # b'hello'

decoded = encoded.decode("utf-8")
print(decoded)  # hello
```

Handle invalid bytes carefully:

```python
data = b"\xff"
print(data.decode("utf-8", errors="replace"))
```


## 42. Why is `''.join(list)` better than repeated string concatenation?

Strings are immutable, so repeated concatenation can create many intermediate strings.

Less efficient:

```python
result = ""
for word in ["a", "b", "c"]:
    result += word
```

Better:

```python
words = ["a", "b", "c"]
result = "".join(words)
print(result)
```

Use `join` when combining many strings.


## 43. Difference between `re.match` and `re.search`

`re.match` checks from the start of the string.

`re.search` checks anywhere in the string.

```python
import re

text = "Order ID: 12345"

print(re.match(r"\d+", text))
print(re.search(r"\d+", text))
```

`re.match` returns `None`, but `re.search` finds the number.


## 44. When should regex be avoided?

Avoid regex when simple string methods are clearer.

Overkill:

```python
import re

email = "test@example.com"
print(re.search("@", email))
```

Simpler:

```python
email = "test@example.com"
print("@" in email)
```

Avoid regex when:

```text
simple string methods work
pattern becomes unreadable
performance risk exists
catastrophic backtracking is possible
```


## 45. What is exception handling?

Exception handling lets a program handle runtime errors gracefully.

```python
try:
    value = int("abc")
except ValueError:
    print("Invalid number")
```

Without exception handling, the program would crash.

With it, you can recover, log, retry, or return a clean error.


## 46. Difference between `Exception` and `BaseException`

`BaseException` is the root of all exceptions.

`Exception` is the base class for most application-level errors.

```text
BaseException
 ├── SystemExit
 ├── KeyboardInterrupt
 └── Exception
      ├── ValueError
      ├── TypeError
      └── RuntimeError
```

Usually catch `Exception`, not `BaseException`.

```python
try:
    risky_call()
except Exception as exc:
    print(exc)
```

Catching `BaseException` may catch system-exit events unintentionally.


## 47. Why should bare `except` be avoided?

Bare `except` catches everything.

Bad:

```python
try:
    risky_call()
except:
    print("Something failed")
```

Better:

```python
try:
    risky_call()
except ValueError as exc:
    print(f"Invalid value: {exc}")
except Exception as exc:
    print(f"Unexpected error: {exc}")
```

Bare `except` hides real bugs and can swallow `KeyboardInterrupt` or `SystemExit`.


## 48. What is `finally` used for?

`finally` always runs, whether an exception occurs or not.

```python
try:
    print("Open resource")
    x = 10 / 0
except ZeroDivisionError:
    print("Error happened")
finally:
    print("Cleanup resource")
```

Use it for cleanup:

```text
close files
release locks
close connections
remove temporary resources
```


## 49. What is `raise from`?

`raise from` explicitly chains exceptions.

```python
def parse_age(value):
    try:
        return int(value)
    except ValueError as exc:
        raise ValueError("Age must be a valid integer") from exc
```

Benefit:

```text
The high-level error is clear.
The original root cause is preserved.
```


## 50. What is exception chaining?

Exception chaining links a new exception to the original exception.

```python
try:
    int("abc")
except ValueError as exc:
    raise RuntimeError("Failed to parse input") from exc
```

Production benefit:

```text
You can show business-friendly errors while preserving technical traceback.
```


## 51. Difference between `raise` and `raise e`

Inside an `except` block, `raise` re-raises the current exception and preserves traceback.

```python
try:
    1 / 0
except ZeroDivisionError:
    raise
```

`raise e` raises the exception object again and may alter traceback context.

```python
try:
    1 / 0
except ZeroDivisionError as e:
    raise e
```

Best practice:

```text
Use raise to re-raise.
Use raise from when wrapping with a new exception.
```


## 52. When should you create custom exceptions?

Create custom exceptions for domain-specific errors.

```python
class PaymentFailedError(Exception):
    pass


def process_payment(amount):
    if amount <= 0:
        raise PaymentFailedError("Invalid payment amount")
```

Use custom exceptions for:

```text
business errors
domain failures
error boundaries
retry classification
clean service-layer handling
```


## 53. What are retryable and non-retryable errors?

Retryable errors are temporary failures:

```text
network timeout
rate limit
temporary service unavailable
database connection issue
```

Non-retryable errors are permanent/input-related failures:

```text
invalid input
authentication failure
permission denied
validation error
bad request
```

Example:

```python
class RetryableError(Exception):
    pass

class NonRetryableError(Exception):
    pass
```

Rule:

```text
Retry temporary failures.
Do not retry bad input.
```


## 54. How do you log exceptions properly?

Use `logger.exception()` inside an `except` block.

```python
import logging

logger = logging.getLogger(__name__)

try:
    int("abc")
except ValueError:
    logger.exception("Failed to parse integer")
```

`logger.exception` includes traceback automatically.

Good logs should include:

```text
message
context
traceback
request id or task id if available
```


## 55. Why should we use `with open()`?

`with open()` automatically closes the file, even if an error occurs.

```python
with open("data.txt", "w", encoding="utf-8") as file:
    file.write("hello")
```

Manual equivalent:

```python
file = open("data.txt", "w", encoding="utf-8")
try:
    file.write("hello")
finally:
    file.close()
```

Use `with open()` because it is safer and cleaner.


## 56. Difference between text mode and binary mode

Text mode works with strings.

```python
with open("notes.txt", "r", encoding="utf-8") as file:
    content = file.read()
    print(type(content))  # str
```

Binary mode works with bytes.

```python
with open("image.png", "rb") as file:
    content = file.read()
    print(type(content))  # bytes
```

Use text mode for text files and binary mode for images, PDFs, audio, and raw uploads.


## 57. Difference between `read()`, `readline()`, and `readlines()`

`read()` reads the full file.

```python
content = file.read()
```

`readline()` reads one line.

```python
line = file.readline()
```

`readlines()` reads all lines into a list.

```python
lines = file.readlines()
```

For large files, prefer iteration:

```python
for line in file:
    print(line)
```


## 58. How would you read a 10GB file in Python?

Read it line by line.

```python
with open("large_file.txt", "r", encoding="utf-8") as file:
    for line in file:
        cleaned = line.strip()
        # process cleaned line
```

Why?

```text
It does not load the entire file into memory.
It streams one line at a time.
```

Avoid:

```python
# file.read()
# file.readlines()
```

---

## 59. How do you handle file encoding issues?

Specify encoding explicitly and handle errors if needed.

```python
with open("data.txt", "r", encoding="utf-8", errors="replace") as file:
    content = file.read()
```

Common options:

```text
errors="strict"   → raise error
errors="ignore"   → skip bad characters
errors="replace"  → replace bad characters
```

Production rule:

```text
Know expected encoding and log bad input files.
```


## 60. `pathlib` vs `os.path`

`pathlib` gives object-oriented path handling.

Using `os.path`:

```python
import os

path = os.path.join("data", "input.txt")
print(os.path.exists(path))
```

Using `pathlib`:

```python
from pathlib import Path

path = Path("data") / "input.txt"
print(path.exists())
```

`pathlib` is cleaner, more readable, and cross-platform.

---

## 61. What happens if you forget to close a file?

Problems:

```text
file descriptor leak
data may not flush
resource exhaustion
file may remain locked
production instability
```

Bad:

```python
file = open("data.txt", "w")
file.write("hello")
# file.close() forgotten
```

Good:

```python
with open("data.txt", "w", encoding="utf-8") as file:
    file.write("hello")
```


## 62. How do you safely process CSV and JSON files?

CSV:

```python
import csv

with open("users.csv", "r", encoding="utf-8", newline="") as file:
    reader = csv.DictReader(file)
    for row in reader:
        print(row["name"])
```

JSON:

```python
import json

with open("config.json", "r", encoding="utf-8") as file:
    config = json.load(file)
```

Handle invalid JSON:

```python
try:
    with open("config.json", "r", encoding="utf-8") as file:
        config = json.load(file)
except json.JSONDecodeError as exc:
    print(f"Invalid JSON: {exc}")
```

Safe practices:

```text
use with open
specify encoding
validate required fields
handle parsing errors
avoid loading huge files blindly
```


## 63. How would you write production-quality Python code for file processing?

Production file processing should be memory-safe, error-safe, encoding-aware, logged, and testable.

```python
import csv
import logging
from pathlib import Path

logger = logging.getLogger(__name__)


def process_csv(input_path: Path, output_path: Path) -> None:
    try:
        with input_path.open("r", encoding="utf-8", newline="") as infile, \
             output_path.open("w", encoding="utf-8", newline="") as outfile:

            reader = csv.DictReader(infile)
            writer = csv.DictWriter(outfile, fieldnames=["name", "email"])
            writer.writeheader()

            for row in reader:
                email = row.get("email", "").strip().lower()
                if not email:
                    continue

                writer.writerow({
                    "name": row.get("name", "").strip(),
                    "email": email,
                })

    except FileNotFoundError:
        logger.exception("Input file not found: %s", input_path)
        raise
    except csv.Error:
        logger.exception("CSV processing failed")
        raise
```

Production checklist:

```text
use pathlib
use with
stream rows
validate input
handle exceptions
log context
avoid loading full file
```


## 64. How do you decide which data structure to use?

Choose based on access pattern.

```text
Need ordered records?              list
Need fixed immutable group?         tuple
Need fast lookup by key?            dict
Need uniqueness/membership check?   set
Need queue operations both ends?    deque
Need frequency count?               Counter
Need grouping?                      defaultdict
Need top-K/min-priority?            heapq
Need sorted insertion/search?       bisect
```

Example:

```python
# O(n) membership
users_list = [101, 102, 103]
print(102 in users_list)

# average O(1) membership
users_set = {101, 102, 103}
print(102 in users_set)
```

Correct data structure improves latency and memory usage.


## 65. How do you make beginner-level Python code production-safe?

Production-safe Python code should be readable, tested, logged, exception-safe, memory-aware, and clear in data structure choice.

Bad:

```python
def process(file):
    data = open(file).readlines()
    result = []
    for row in data:
        result.append(row.strip().lower())
    return result
```

Better:

```python
from pathlib import Path


def process_file(path: Path) -> list[str]:
    result = []

    with path.open("r", encoding="utf-8") as file:
        for line in file:
            cleaned = line.strip().lower()
            if cleaned:
                result.append(cleaned)

    return result
```

Even better for huge files:

```python
from collections.abc import Iterator
from pathlib import Path


def iter_clean_lines(path: Path) -> Iterator[str]:
    with path.open("r", encoding="utf-8") as file:
        for line in file:
            cleaned = line.strip().lower()
            if cleaned:
                yield cleaned
```

Production-safe checklist:

```text
Use with for resources
Use specific exceptions
Use correct data structures
Avoid mutable defaults
Avoid loading huge data into memory
Log useful context
Write tests
Keep functions small
```

## Phase 1 Most Important Interview Areas

1. **Mutable vs Immutable Objects**
   - `list`, `dict`, `set` are mutable
   - `int`, `str`, `tuple`, `float`, `bool` are immutable

2. **`is` vs `==`**
   - `is` checks identity
   - `==` checks value equality

3. **Mutable Default Argument Problem**
   - Why `items=[]` is dangerous
   - Correct approach: `items=None`

4. **List vs Tuple vs Set vs Dict**
   - When to use each data structure
   - Performance and use cases

5. **Dictionary and Set Internals**
   - Hash table
   - Average `O(1)` lookup
   - Hashable keys

6. **List Operation Complexity**
   - Access: `O(1)`
   - Search: `O(n)`
   - Append: average `O(1)`
   - Insert/delete at beginning: `O(n)`

7. **Python Object Reference Passing**
   - Mutation affects caller
   - Rebinding does not affect caller

8. **Function Arguments**
   - Positional arguments
   - Keyword arguments
   - Default arguments
   - `*args`
   - `**kwargs`

9. **LEGB Scope Rule**
   - Local
   - Enclosing
   - Global
   - Built-in

10. **`global` vs `nonlocal`**
   - `global` modifies module-level variable
   - `nonlocal` modifies enclosing function variable

11. **Python Execution Flow**
   - Source code
   - Bytecode
   - Python Virtual Machine

12. **CPython Basics**
   - CPython implementation
   - Bytecode
   - `.pyc`
   - `__pycache__`

13. **`__name__ == "__main__"`**
   - Prevents code from running during import
   - Separates reusable code from script execution

14. **String Immutability**
   - Strings cannot be changed in place
   - New strings are created after modification

15. **`str` vs `bytes`**
   - `str` is text
   - `bytes` is binary data
   - Encoding and decoding

16. **Truthy and Falsy Values**
   - `None`, `False`, `0`, `""`, `[]`, `{}` are falsy
   - Important for validation bugs

17. **Exception Handling**
   - `try`
   - `except`
   - `else`
   - `finally`
   - Catch specific exceptions

18. **`raise` vs `raise from`**
   - `raise` re-raises current exception
   - `raise from` preserves root cause while wrapping error

19. **File Handling**
   - `with open()`
   - Text mode vs binary mode
   - Automatic cleanup

20. **Reading Large Files Safely**
   - Avoid `file.read()` for huge files
   - Process line by line
   - Keep memory usage low