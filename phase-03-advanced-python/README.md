# Phase 3: Advanced Python

[Back to main roadmap](../README.md)

This phase builds advanced Python understanding. Treat it as learning how Python objects behave deeply, how classes integrate with Python syntax, how protocols and dunder methods power the language, how dataclasses and typing improve design, how descriptors and metaclasses work behind frameworks, and how memory management and garbage collection affect long-running production systems.

By the end of this phase, you should be comfortable with Advanced OOP, dunder methods, the Python data model, dataclasses, typing, descriptors, metaclasses, memory management, garbage collection, and mocking/patching advanced Python code.

## Modules Roadmap

| Module | Context |
|--------|---------|
| [Module 1: Advanced OOP](module-01-advanced-oop/README.md) | Understand how Python classes model behavior using inheritance, composition, polymorphism, abstraction, class methods, static methods, properties, MRO, mixins, and interfaces. |
| [Module 2: Dunder Methods](module-02-dunder-methods/README.md) | Understand how special methods like `__init__`, `__new__`, `__str__`, `__repr__`, `__eq__`, `__hash__`, `__iter__`, `__enter__`, and `__call__` customize object behavior. |
| [Module 3: Python Data Model](module-03-python-data-model/README.md) | Understand how Python syntax maps to protocols such as iteration, containers, callables, context managers, descriptors, attribute access, truth testing, equality, and hashing. |
| [Module 4: Dataclasses](module-04-dataclasses/README.md) | Understand how dataclasses reduce boilerplate for value objects, DTOs, configuration objects, immutable models, comparison behavior, default values, and post-initialization logic. |
| [Module 5: Typing](module-05-typing/README.md) | Understand how type hints, `Optional`, `Union`, `Any`, `Callable`, `Iterable`, `Protocol`, `Generic`, `TypeVar`, `TypedDict`, and static checkers improve code correctness. |
| [Module 6: Descriptors](module-06-descriptors/README.md) | Understand how `__get__`, `__set__`, and `__delete__` control attribute access and power properties, methods, class methods, static methods, validation fields, and framework internals. |
| [Module 7: Metaclasses](module-07-metaclasses/README.md) | Understand how classes are created, how `type` works, how metaclasses customize class creation, and why frameworks use them for registration, validation, and declarative APIs. |
| [Module 8: Memory Management](module-08-memory-management/README.md) | Understand how Python allocates objects, uses references, manages object lifetimes, handles memory growth, uses weak references, and how to debug memory-heavy code. |
| [Module 9: Garbage Collection](module-09-garbage-collection/README.md) | Understand how reference counting, cyclic references, generational garbage collection, finalizers, weak references, and the `gc` module work in long-running programs. |
| [Module 10: Mocking and Patching](module-10-mocking-and-patching/README.md) | Understand how to isolate advanced Python code using `Mock`, `MagicMock`, `patch`, `patch.object`, `side_effect`, `return_value`, `autospec`, monkeypatching, and correct patch targets. |

## Production Scenarios

## 1. Designing Classes with Clear Responsibility

**Production Scenario**

A service class grows too large because it handles validation, business logic, formatting, persistence, and external calls together.

**Example**

```python
class PaymentValidator:
    def validate_amount(self, amount):
        return amount > 0


class PaymentCalculator:
    def calculate_total(self, amount, tax):
        return amount + tax


class PaymentService:
    def __init__(self, validator, calculator):
        self.validator = validator
        self.calculator = calculator

    def process(self, amount, tax):
        if not self.validator.validate_amount(amount):
            raise ValueError("Invalid amount")

        return self.calculator.calculate_total(amount, tax)
```

**Explanation**

Advanced OOP is not about creating many classes. It is about separating responsibilities so code is easier to test, extend, and maintain.

## 2. Choosing Composition Over Inheritance

**Production Scenario**

A class hierarchy becomes difficult to maintain because every new behavior requires another subclass.

**Bad Example**

```python
class Report:
    def generate_pdf(self):
        pass

    def send_email(self):
        pass
```

**Better Example**

```python
class PdfGenerator:
    def generate(self):
        return "PDF generated"


class EmailSender:
    def send(self, message):
        return f"Sent: {message}"


class ReportService:
    def __init__(self, generator, sender):
        self.generator = generator
        self.sender = sender

    def generate_and_send(self):
        report = self.generator.generate()
        return self.sender.send(report)
```

**Explanation**

Composition makes behavior replaceable. This is useful for testing, feature changes, and production flexibility.

## 3. Using Polymorphism for Replaceable Behavior

**Production Scenario**

A service supports multiple notification providers such as email, SMS, and WhatsApp.

**Example**

```python
class EmailNotifier:
    def send(self, message):
        return f"Email sent: {message}"


class SmsNotifier:
    def send(self, message):
        return f"SMS sent: {message}"


def notify_user(notifier, message):
    return notifier.send(message)


print(notify_user(EmailNotifier(), "Welcome"))
print(notify_user(SmsNotifier(), "Welcome"))
```

**Explanation**

Polymorphism allows different objects to be used through the same interface. Python often uses duck typing for this.

## 4. Avoiding Inheritance Misuse

**Production Scenario**

A developer uses inheritance only to reuse code, even when the relationship is not truly “is-a”.

**Bad Example**

```python
class DatabaseConnection:
    def connect(self):
        return "connected"


class UserService(DatabaseConnection):
    pass
```

**Better Example**

```python
class DatabaseConnection:
    def connect(self):
        return "connected"


class UserService:
    def __init__(self, db):
        self.db = db

    def get_user(self):
        return self.db.connect()
```

**Explanation**

Inheritance should model an actual relationship. For dependency usage, composition is usually better.

## 5. Using `__repr__` for Debugging

**Production Scenario**

Logs show unreadable object output, making debugging harder.

**Example**

```python
class User:
    def __init__(self, user_id, email):
        self.user_id = user_id
        self.email = email

    def __repr__(self):
        return f"User(user_id={self.user_id!r}, email={self.email!r})"


user = User(101, "subrata@example.com")

print(user)
```

**Explanation**

`__repr__` should give a developer-friendly representation that helps debugging.

## 6. Using `__str__` for User-Friendly Output

**Production Scenario**

You want a clean readable label for display or logs.

**Example**

```python
class PaymentStatus:
    def __init__(self, status):
        self.status = status

    def __str__(self):
        return self.status.title()


status = PaymentStatus("success")

print(str(status))
```

**Explanation**

`__str__` is for human-friendly output. `__repr__` is for developer/debugging output.

## 7. Implementing Equality Correctly

**Production Scenario**

Two value objects represent the same business entity but compare as different objects.

**Bad Example**

```python
class User:
    def __init__(self, user_id):
        self.user_id = user_id


print(User(1) == User(1))
```

**Better Example**

```python
class User:
    def __init__(self, user_id):
        self.user_id = user_id

    def __eq__(self, other):
        if not isinstance(other, User):
            return NotImplemented

        return self.user_id == other.user_id


print(User(1) == User(1))
```

**Explanation**

By default, objects compare by identity. Implement `__eq__` when value-based comparison is needed.

## 8. Implementing Hashable Objects Safely

**Production Scenario**

You want to use custom objects as dictionary keys or set values.

**Example**

```python
class UserKey:
    def __init__(self, user_id):
        self.user_id = user_id

    def __eq__(self, other):
        if not isinstance(other, UserKey):
            return NotImplemented

        return self.user_id == other.user_id

    def __hash__(self):
        return hash(self.user_id)


users = {UserKey(101): "Subrata"}

print(users[UserKey(101)])
```

**Explanation**

If two objects are equal, their hash must also be equal. Hashable objects should usually be immutable.

## 9. Creating Callable Objects with `__call__`

**Production Scenario**

You need an object that stores configuration but behaves like a function.

**Example**

```python
class MinLengthValidator:
    def __init__(self, min_length):
        self.min_length = min_length

    def __call__(self, value):
        return len(value) >= self.min_length


validate_password = MinLengthValidator(8)

print(validate_password("abc"))
print(validate_password("strongpass"))
```

**Explanation**

`__call__` allows an instance to be called like a function while still storing state.

## 10. Creating Container-Like Objects

**Production Scenario**

You want a custom collection object that supports `len()`, membership checks, and iteration.

**Example**

```python
class UserCollection:
    def __init__(self, users):
        self.users = users

    def __len__(self):
        return len(self.users)

    def __iter__(self):
        return iter(self.users)

    def __contains__(self, user):
        return user in self.users


collection = UserCollection(["A", "B", "C"])

print(len(collection))
print("A" in collection)

for user in collection:
    print(user)
```

**Explanation**

Python syntax calls dunder methods internally. This lets custom objects behave like built-in containers.

## 11. Using Dataclasses for DTOs

**Production Scenario**

You need a clean object for carrying data between layers.

**Example**

```python
from dataclasses import dataclass


@dataclass
class UserDTO:
    user_id: int
    email: str
    is_active: bool = True


user = UserDTO(user_id=101, email="subrata@example.com")

print(user)
```

**Explanation**

Dataclasses reduce boilerplate by generating `__init__`, `__repr__`, and comparison methods.

## 12. Avoiding Mutable Defaults in Dataclasses

**Production Scenario**

Multiple dataclass instances accidentally share the same list.

**Bad Example**

```python
from dataclasses import dataclass


# This is invalid and dataclasses will reject it:
# @dataclass
# class User:
#     tags: list = []
```

**Better Example**

```python
from dataclasses import dataclass, field


@dataclass
class User:
    name: str
    tags: list[str] = field(default_factory=list)


user1 = User("A")
user2 = User("B")

user1.tags.append("python")

print(user1.tags)
print(user2.tags)
```

**Explanation**

Use `default_factory` for mutable defaults so every instance gets its own object.

## 13. Using Frozen Dataclasses for Immutable Values

**Production Scenario**

A money/config/value object should not change after creation.

**Example**

```python
from dataclasses import dataclass
from decimal import Decimal


@dataclass(frozen=True)
class Money:
    amount: Decimal
    currency: str


price = Money(Decimal("100.00"), "INR")

# price.amount = Decimal("200.00")  # error
```

**Explanation**

Frozen dataclasses help create immutable value objects. This reduces accidental mutation bugs.

## 14. Using `__post_init__` for Validation

**Production Scenario**

A dataclass should validate its values after initialization.

**Example**

```python
from dataclasses import dataclass


@dataclass
class PaymentRequest:
    amount: int
    currency: str

    def __post_init__(self):
        if self.amount <= 0:
            raise ValueError("Amount must be positive")

        if not self.currency:
            raise ValueError("Currency is required")


request = PaymentRequest(amount=100, currency="INR")
```

**Explanation**

`__post_init__` runs after dataclass initialization and is useful for validation or derived fields.

## 15. Using Type Hints for Safer Code

**Production Scenario**

A function receives wrong input types and fails later in production.

**Example**

```python
def calculate_total(amount: int, tax: int) -> int:
    return amount + tax


total = calculate_total(100, 18)

print(total)
```

**Explanation**

Type hints document expected types and help static checkers catch mistakes before runtime.

## 16. Using `Optional` Correctly

**Production Scenario**

A value may be missing, and code must handle `None` safely.

**Example**

```python
from typing import Optional


def get_user_email(user: dict) -> Optional[str]:
    return user.get("email")


email = get_user_email({})

if email is not None:
    print(email.lower())
```

**Explanation**

`Optional[str]` means the value can be `str` or `None`. Always handle the `None` case.

## 17. Using `TypedDict` for Dictionary Payloads

**Production Scenario**

Your service uses dictionaries for payloads but needs clearer structure.

**Example**

```python
from typing import TypedDict


class UserPayload(TypedDict):
    user_id: int
    email: str
    is_active: bool


def process_user(payload: UserPayload) -> str:
    return payload["email"].lower()
```

**Explanation**

`TypedDict` gives structure to dictionaries without converting them into classes.

## 18. Using `Protocol` for Interface-Like Design

**Production Scenario**

You want to accept any object that has a `send()` method, without forcing inheritance.

**Example**

```python
from typing import Protocol


class Notifier(Protocol):
    def send(self, message: str) -> bool:
        ...


class EmailNotifier:
    def send(self, message: str) -> bool:
        return True


def notify(notifier: Notifier, message: str) -> bool:
    return notifier.send(message)


print(notify(EmailNotifier(), "Hello"))
```

**Explanation**

`Protocol` supports structural typing. If an object has the required methods, it matches the protocol.

## 19. Using Generics for Reusable Typed Code

**Production Scenario**

You need a reusable response wrapper that can hold different data types.

**Example**

```python
from dataclasses import dataclass
from typing import Generic, TypeVar

T = TypeVar("T")


@dataclass
class Response(Generic[T]):
    data: T
    success: bool


user_response = Response[dict](data={"id": 1}, success=True)
id_response = Response[int](data=101, success=True)
```

**Explanation**

Generics allow reusable classes and functions while preserving type information.

## 20. Using Properties for Controlled Attribute Access

**Production Scenario**

You want to expose an attribute but validate changes.

**Example**

```python
class Account:
    def __init__(self, balance):
        self._balance = balance

    @property
    def balance(self):
        return self._balance

    @balance.setter
    def balance(self, value):
        if value < 0:
            raise ValueError("Balance cannot be negative")

        self._balance = value


account = Account(100)
account.balance = 200
```

**Explanation**

`property` uses the descriptor protocol internally. It lets you control access without changing the public API.

## 21. Creating a Descriptor for Reusable Validation

**Production Scenario**

Multiple classes need the same validation rule for positive numbers.

**Example**

```python
class PositiveNumber:
    def __set_name__(self, owner, name):
        self.private_name = f"_{name}"

    def __get__(self, instance, owner):
        if instance is None:
            return self

        return getattr(instance, self.private_name)

    def __set__(self, instance, value):
        if value <= 0:
            raise ValueError("Value must be positive")

        setattr(instance, self.private_name, value)


class Product:
    price = PositiveNumber()

    def __init__(self, price):
        self.price = price


product = Product(100)

print(product.price)
```

**Explanation**

Descriptors let you reuse attribute access logic across many classes.

## 22. Understanding Method Binding

**Production Scenario**

A decorator or framework needs to understand why `self` is passed automatically.

**Example**

```python
class Service:
    def process(self):
        return "done"


service = Service()

print(Service.process)
print(service.process)
```

**Explanation**

Functions defined in classes are descriptors. When accessed from an instance, Python binds the instance as `self`.

## 23. Using Metaclasses for Class Registration

**Production Scenario**

A framework needs to automatically register handler classes when they are defined.

**Example**

```python
class HandlerMeta(type):
    registry = {}

    def __new__(mcls, name, bases, namespace):
        cls = super().__new__(mcls, name, bases, namespace)

        if name != "BaseHandler":
            mcls.registry[name] = cls

        return cls


class BaseHandler(metaclass=HandlerMeta):
    pass


class PaymentHandler(BaseHandler):
    pass


print(HandlerMeta.registry)
```

**Explanation**

Metaclasses customize class creation. Use them carefully because they make code harder to understand.

## 24. Avoiding Metaclass Overuse

**Production Scenario**

A team uses metaclasses for simple behavior that could be solved with decorators.

**Better Example**

```python
registry = {}


def register(cls):
    registry[cls.__name__] = cls
    return cls


@register
class PaymentHandler:
    pass


print(registry)
```

**Explanation**

Class decorators are often simpler than metaclasses. Use metaclasses only when class creation itself must be controlled.

## 25. Debugging Memory Growth with References

**Production Scenario**

A background worker slowly consumes more memory after processing many tasks.

**Example**

```python
cache = {}


def process_task(task_id, payload):
    cache[task_id] = payload
```

**Explanation**

If `cache` keeps growing and never evicts data, objects remain referenced and cannot be freed.

## 26. Using Weak References to Avoid Keeping Objects Alive

**Production Scenario**

You want to track objects without preventing garbage collection.

**Example**

```python
import weakref


class User:
    pass


user = User()
user_ref = weakref.ref(user)

print(user_ref() is user)

del user

print(user_ref())
```

**Explanation**

A weak reference does not increase the strong reference count. It allows the object to be collected.

## 27. Using `tracemalloc` to Debug Memory

**Production Scenario**

Memory usage grows after deployment and you need to identify where allocations happen.

**Example**

```python
import tracemalloc

tracemalloc.start()

data = [list(range(1000)) for _ in range(100)]

snapshot = tracemalloc.take_snapshot()

for stat in snapshot.statistics("lineno")[:3]:
    print(stat)
```

**Explanation**

`tracemalloc` helps find memory allocation sources in Python code.

## 28. Understanding Reference Counting

**Production Scenario**

You need to explain why some objects are cleaned up immediately when no references remain.

**Example**

```python
import sys

items = []

print(sys.getrefcount(items))
```

**Explanation**

CPython uses reference counting. When an object's reference count reaches zero, it can be deallocated.

## 29. Handling Cyclic References

**Production Scenario**

Two objects reference each other, so reference counting alone cannot immediately free them.

**Example**

```python
class Node:
    def __init__(self):
        self.other = None


a = Node()
b = Node()

a.other = b
b.other = a
```

**Explanation**

This creates a cycle. CPython's cyclic garbage collector can detect and clean unreachable cycles.

## 30. Mocking External Dependencies in Tests

**Production Scenario**

A function calls an external API, but tests should not make real network calls.

**Example**

```python
from unittest.mock import Mock


def send_notification(client, message):
    return client.send(message)


def test_send_notification():
    client = Mock()
    client.send.return_value = True

    result = send_notification(client, "Hello")

    assert result is True
    client.send.assert_called_once_with("Hello")
```

**Explanation**

Mocks isolate the unit being tested and let you verify interactions.

## 31. Patching the Correct Target

**Production Scenario**

A patch does not work because it patches the original location instead of where the object is used.

**Example**

```python
from unittest.mock import patch


def get_token():
    return "real-token"


def call_service():
    return get_token()


def test_call_service():
    with patch("__main__.get_token", return_value="fake-token"):
        assert call_service() == "fake-token"
```

**Explanation**

Patch where the dependency is looked up, not always where it was originally defined.

## 32. Using `side_effect` for Multiple Outcomes

**Production Scenario**

You need to test retry behavior where the first call fails and the second call succeeds.

**Example**

```python
from unittest.mock import Mock


client = Mock()
client.call.side_effect = [TimeoutError("timeout"), "success"]

try:
    client.call()
except TimeoutError:
    pass

print(client.call())
```

**Explanation**

`side_effect` can raise exceptions, return multiple values, or execute custom logic.

## 33. Using `autospec` to Catch Wrong Mock Usage

**Production Scenario**

A test passes even though the mocked function is called with the wrong arguments.

**Example**

```python
from unittest.mock import patch


def send_email(to, subject):
    return True


with patch("__main__.send_email", autospec=True) as mock_send:
    mock_send("a@test.com", "Hello")
    mock_send.assert_called_once_with("a@test.com", "Hello")
```

**Explanation**

`autospec` makes mocks follow the real function signature more closely.

## 34. Testing Dataclass Validation

**Production Scenario**

You need to ensure invalid dataclass values fail fast.

**Example**

```python
from dataclasses import dataclass
import pytest


@dataclass
class Payment:
    amount: int

    def __post_init__(self):
        if self.amount <= 0:
            raise ValueError("Amount must be positive")


def test_payment_amount_validation():
    with pytest.raises(ValueError):
        Payment(0)
```

**Explanation**

Advanced Python features should still be tested like normal production code.

## 35. Combining Advanced Python Concepts

**Production Scenario**

A service uses dataclasses, typing, protocols, and mockable dependency injection.

**Example**

```python
from dataclasses import dataclass
from typing import Protocol


@dataclass(frozen=True)
class EmailMessage:
    to: str
    subject: str
    body: str


class EmailClient(Protocol):
    def send(self, message: EmailMessage) -> bool:
        ...


class NotificationService:
    def __init__(self, client: EmailClient):
        self.client = client

    def notify(self, message: EmailMessage) -> bool:
        return self.client.send(message)
```

**Explanation**

This design is typed, testable, replaceable, and production-friendly.

## Interview Follow-ups

## 1. What is advanced OOP in Python?

Advanced OOP means using classes carefully with inheritance, composition, polymorphism, abstraction, MRO, mixins, properties, and protocols.

```python
class Notifier:
    def send(self, message):
        raise NotImplementedError


class EmailNotifier(Notifier):
    def send(self, message):
        return f"Email sent: {message}"
```

The goal is maintainable design, not just creating classes.

## 2. What is the difference between inheritance and composition?

Inheritance models an “is-a” relationship. Composition models a “has-a” relationship.

```python
class Engine:
    def start(self):
        return "engine started"


class Car:
    def __init__(self, engine):
        self.engine = engine

    def start(self):
        return self.engine.start()
```

Composition is often more flexible because dependencies can be replaced.

## 3. What is polymorphism?

Polymorphism means different objects can be used through the same interface.

```python
class PdfExporter:
    def export(self):
        return "PDF"


class CsvExporter:
    def export(self):
        return "CSV"


def export_report(exporter):
    return exporter.export()
```

Python supports polymorphism naturally through duck typing.

## 4. What is duck typing?

Duck typing means Python cares about behavior, not exact class type.

```python
class FileLike:
    def write(self, text):
        print(text)


def save(writer):
    writer.write("data")


save(FileLike())
```

If an object has the required method, it can be used.

## 5. What is MRO?

MRO means Method Resolution Order. It is the order Python uses to search for methods in inheritance.

```python
class A:
    pass


class B(A):
    pass


class C(B):
    pass


print(C.mro())
```

MRO is important in multiple inheritance.

## 6. What does `super()` do?

`super()` delegates method calls to the next class in the MRO.

```python
class Parent:
    def greet(self):
        return "parent"


class Child(Parent):
    def greet(self):
        return super().greet() + " child"


print(Child().greet())
```

It is commonly used in inheritance chains.

## 7. What is a mixin?

A mixin is a small reusable class that adds behavior.

```python
class JsonMixin:
    def to_json(self):
        return self.__dict__


class User(JsonMixin):
    def __init__(self, name):
        self.name = name


print(User("Subrata").to_json())
```

Mixins should be focused and not own main business identity.

## 8. What is abstraction?

Abstraction hides internal details and exposes a clear interface.

```python
class PaymentGateway:
    def charge(self, amount):
        raise NotImplementedError
```

Users of the class should know what it does, not every internal step.

## 9. What is the difference between `@staticmethod` and `@classmethod`?

`staticmethod` does not receive `self` or `cls`.

`classmethod` receives the class as `cls`.

```python
class User:
    @staticmethod
    def normalize_email(email):
        return email.strip().lower()

    @classmethod
    def create_guest(cls):
        return cls()
```

Use `classmethod` for alternative constructors or class-level behavior.

## 10. What is `@property`?

`property` exposes a method like an attribute.

```python
class User:
    def __init__(self, email):
        self._email = email

    @property
    def email(self):
        return self._email.lower()


user = User("A@Test.Com")

print(user.email)
```

It is useful for validation, computed values, or backward-compatible API changes.

## 11. What is `__new__`?

`__new__` creates an object before `__init__` initializes it.

```python
class User:
    def __new__(cls, *args, **kwargs):
        print("creating object")
        return super().__new__(cls)

    def __init__(self):
        print("initializing object")


User()
```

Use `__new__` rarely, usually for immutable objects or advanced object creation.

## 12. What is `__init__`?

`__init__` initializes an already-created object.

```python
class User:
    def __init__(self, name):
        self.name = name
```

It does not create the object; it configures it.

## 13. Difference between `__str__` and `__repr__`?

`__str__` is user-friendly. `__repr__` is developer-friendly.

```python
class User:
    def __repr__(self):
        return "User()"

    def __str__(self):
        return "User display"
```

Use `__repr__` for logs/debugging and `__str__` for readable output.

## 14. What is `__eq__`?

`__eq__` controls equality using `==`.

```python
class User:
    def __init__(self, user_id):
        self.user_id = user_id

    def __eq__(self, other):
        return isinstance(other, User) and self.user_id == other.user_id
```

Without it, objects compare by identity.

## 15. What is `__hash__`?

`__hash__` returns a hash value for an object.

```python
class UserKey:
    def __init__(self, user_id):
        self.user_id = user_id

    def __hash__(self):
        return hash(self.user_id)
```

Hashable objects can be used as dict keys or set members.

## 16. What is the rule between `__eq__` and `__hash__`?

If two objects are equal, their hash values must also be equal.

```python
a == b
hash(a) == hash(b)
```

Mutable objects should usually not be hashable.

## 17. What is `__call__`?

`__call__` makes an object callable like a function.

```python
class Doubler:
    def __call__(self, value):
        return value * 2


double = Doubler()

print(double(10))
```

Useful for configurable callable behavior.

## 18. What are container dunder methods?

Container dunder methods let objects behave like containers.

```python
class Bag:
    def __init__(self, items):
        self.items = items

    def __len__(self):
        return len(self.items)

    def __contains__(self, item):
        return item in self.items
```

Examples include `__len__`, `__iter__`, `__getitem__`, and `__contains__`.

## 19. What is the Python data model?

The Python data model defines how objects interact with language syntax.

```python
len(obj)       # calls obj.__len__()
obj[key]       # calls obj.__getitem__()
for x in obj   # calls obj.__iter__()
```

It lets custom objects integrate with Python naturally.

## 20. What is a protocol in Python?

A protocol is a set of methods an object should support.

```python
class SizedObject:
    def __len__(self):
        return 10


print(len(SizedObject()))
```

Protocols allow behavior-based design.

## 21. What is a dataclass?

A dataclass is a class decorator that generates boilerplate methods.

```python
from dataclasses import dataclass


@dataclass
class User:
    user_id: int
    email: str
```

It generates methods like `__init__` and `__repr__`.

## 22. What is `field(default_factory=...)`?

It creates a fresh default value for each dataclass instance.

```python
from dataclasses import dataclass, field


@dataclass
class User:
    tags: list[str] = field(default_factory=list)
```

Use it for mutable defaults.

## 23. What is a frozen dataclass?

A frozen dataclass is mostly immutable after creation.

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class Config:
    env: str
```

It helps prevent accidental mutation.

## 24. What is `__post_init__`?

`__post_init__` runs after dataclass initialization.

```python
from dataclasses import dataclass


@dataclass
class User:
    email: str

    def __post_init__(self):
        self.email = self.email.lower()
```

Use it for validation or derived values.

## 25. Dataclass vs normal class?

Use dataclass for data-focused objects. Use normal classes for behavior-heavy objects.

```python
from dataclasses import dataclass


@dataclass
class Point:
    x: int
    y: int
```

Dataclasses reduce boilerplate but should not replace every class.

## 26. What are type hints?

Type hints describe expected input and output types.

```python
def add(a: int, b: int) -> int:
    return a + b
```

They help readability and static analysis.

## 27. Does Python enforce type hints at runtime?

No. Python does not enforce type hints by default.

```python
def add(a: int, b: int) -> int:
    return a + b


print(add("a", "b"))
```

Use static checkers like mypy or pyright to catch type issues.

## 28. What is `Any`?

`Any` disables strict type checking for that value.

```python
from typing import Any


def process(value: Any) -> Any:
    return value
```

Use it carefully because it reduces type safety.

## 29. What is `Optional`?

`Optional[str]` means `str | None`.

```python
from typing import Optional


def get_email() -> Optional[str]:
    return None
```

Always handle the `None` case.

## 30. What is `Union`?

`Union` means a value can be one of multiple types.

```python
from typing import Union


def normalize(value: Union[int, str]) -> str:
    return str(value)
```

In modern Python, you can also write `int | str`.

## 31. What is `TypedDict`?

`TypedDict` gives type structure to dictionaries.

```python
from typing import TypedDict


class UserPayload(TypedDict):
    user_id: int
    email: str
```

Useful for JSON-like payloads.

## 32. What is `Protocol`?

`Protocol` defines behavior an object should support.

```python
from typing import Protocol


class Writer(Protocol):
    def write(self, text: str) -> None:
        ...
```

It supports structural typing.

## 33. What is `Generic`?

`Generic` lets classes or functions work with different types while preserving type information.

```python
from typing import Generic, TypeVar

T = TypeVar("T")


class Box(Generic[T]):
    def __init__(self, value: T):
        self.value = value
```

## 34. What is a descriptor?

A descriptor is an object that controls attribute access using `__get__`, `__set__`, or `__delete__`.

```python
class Descriptor:
    def __get__(self, instance, owner):
        return "value"


class MyClass:
    attr = Descriptor()


print(MyClass().attr)
```

Descriptors power properties, methods, class methods, and static methods.

## 35. What is a data descriptor?

A data descriptor implements `__set__` or `__delete__`.

```python
class DataDescriptor:
    def __get__(self, instance, owner):
        return "get"

    def __set__(self, instance, value):
        print("set")
```

Data descriptors take priority over instance attributes.

## 36. What is a non-data descriptor?

A non-data descriptor only implements `__get__`.

```python
class NonDataDescriptor:
    def __get__(self, instance, owner):
        return "get"
```

Instance attributes can override non-data descriptors.

## 37. How does `property` use descriptors?

`property` is implemented using the descriptor protocol.

```python
class User:
    @property
    def name(self):
        return "Subrata"
```

When `user.name` is accessed, descriptor logic runs.

## 38. How are methods descriptors?

Functions stored in a class implement descriptor behavior.

```python
class User:
    def greet(self):
        return "hello"


user = User()

print(user.greet)
```

Accessing `user.greet` creates a bound method with `self`.

## 39. What is a metaclass?

A metaclass is the class of a class.

```python
class User:
    pass


print(type(User))
```

Usually, the metaclass is `type`.

## 40. How are classes created in Python?

Python executes the class body, builds a namespace, and calls the metaclass to create the class object.

```python
class User:
    role = "admin"
```

The class itself is an object.

## 41. When should you use metaclasses?

Use metaclasses when you need to customize class creation.

Common use cases:

```text
automatic registration
validation at class creation
declarative framework APIs
enforcing class rules
```

Avoid them when decorators or normal classes are enough.

## 42. Class decorator vs metaclass?

Class decorators modify a class after it is created. Metaclasses control how the class is created.

```python
def register(cls):
    return cls


@register
class User:
    pass
```

Class decorators are simpler and should usually be preferred.

## 43. What is reference counting?

Reference counting tracks how many references point to an object.

```python
import sys

items = []

print(sys.getrefcount(items))
```

In CPython, when reference count reaches zero, the object can be deallocated.

## 44. What is garbage collection?

Garbage collection frees memory from objects that are no longer reachable.

```python
import gc

gc.collect()
```

CPython uses reference counting plus cyclic garbage collection.

## 45. What is a cyclic reference?

A cyclic reference happens when objects reference each other.

```python
a = []
b = []

a.append(b)
b.append(a)
```

Reference counting alone cannot immediately clean cycles. The cyclic GC handles them.

## 46. What is `__del__`?

`__del__` is a finalizer called when an object is about to be destroyed.

```python
class Resource:
    def __del__(self):
        print("cleanup")
```

Avoid relying on `__del__` for important cleanup. Use context managers instead.

## 47. What are weak references?

Weak references reference an object without keeping it alive.

```python
import weakref


class User:
    pass


user = User()
ref = weakref.ref(user)

print(ref())
```

Useful for caches and observer patterns.

## 48. What is `tracemalloc`?

`tracemalloc` traces memory allocations in Python.

```python
import tracemalloc

tracemalloc.start()

data = [1, 2, 3]

snapshot = tracemalloc.take_snapshot()
```

It helps debug memory growth.

## 49. What can cause memory leaks in Python?

Common causes:

```text
global caches
large lists or dictionaries
closures holding references
cycles with finalizers
unbounded queues
long-lived objects
```

A memory leak often means objects are still reachable.

## 50. What is `Mock`?

`Mock` is a fake object used in tests.

```python
from unittest.mock import Mock

client = Mock()
client.send.return_value = True

print(client.send("hello"))
```

Mocks isolate code from real dependencies.

## 51. What is `MagicMock`?

`MagicMock` supports magic methods by default.

```python
from unittest.mock import MagicMock

items = MagicMock()
items.__len__.return_value = 3

print(len(items))
```

Use it when mocking objects that use dunder methods.

## 52. What is `patch`?

`patch` temporarily replaces an object during a test.

```python
from unittest.mock import patch


def get_value():
    return "real"


with patch("__main__.get_value", return_value="fake"):
    print(get_value())
```

It restores the original object afterward.

## 53. What is `patch.object`?

`patch.object` patches an attribute on an object.

```python
from unittest.mock import patch


class Service:
    def call(self):
        return "real"


service = Service()

with patch.object(service, "call", return_value="fake"):
    print(service.call())
```

## 54. What is `return_value`?

`return_value` sets what a mock returns when called.

```python
from unittest.mock import Mock

mock_func = Mock(return_value=10)

print(mock_func())
```

## 55. What is `side_effect`?

`side_effect` controls mock behavior using exceptions, lists, or functions.

```python
from unittest.mock import Mock

mock_call = Mock(side_effect=[1, 2, 3])

print(mock_call())
print(mock_call())
```

It is useful for retry and failure tests.

## 56. What is `assert_called_once_with`?

It verifies that a mock was called once with specific arguments.

```python
from unittest.mock import Mock

sender = Mock()
sender.send("hello")

sender.send.assert_called_once_with("hello")
```

It is useful for interaction testing.

## 57. What is `autospec`?

`autospec` makes a mock follow the real object's signature.

```python
from unittest.mock import patch


def add(a, b):
    return a + b


with patch("__main__.add", autospec=True) as mock_add:
    mock_add(1, 2)
```

It helps catch wrong arguments in tests.

## 58. Where should you patch?

Patch where the dependency is looked up, not necessarily where it is defined.

```python
# If module_a imports get_token and uses module_a.get_token,
# patch module_a.get_token.
```

Wrong patch target is a common reason mocks do not work.

## 59. When should mocking be avoided?

Avoid mocking when a simple real object or fake object is clearer.

```python
class FakeEmailClient:
    def __init__(self):
        self.sent = []

    def send(self, message):
        self.sent.append(message)
        return True
```

Over-mocking can make tests brittle.

## 60. How do you test advanced Python code well?

Test behavior, not implementation details.

```python
def test_user_repr():
    user = User(1, "a@test.com")

    assert "User" in repr(user)
```

Use mocks for external dependencies, not every internal method.

## 61. How do you test dataclasses?

Test defaults, validation, immutability, and conversion behavior.

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class User:
    user_id: int


def test_user():
    assert User(1).user_id == 1
```

## 62. How do you test descriptors?

Test get and set behavior.

```python
def test_positive_number_descriptor():
    product = Product(100)

    assert product.price == 100
```

Also test invalid values.

## 63. How do you test memory-sensitive code?

Use small controlled inputs and verify memory behavior with tools when needed.

```python
def generate_numbers():
    for number in range(10):
        yield number


def test_generate_numbers():
    assert list(generate_numbers()) == list(range(10))
```

Prefer generators for streaming logic.

## 64. How do you explain descriptors in an interview?

A descriptor is an object that customizes attribute access.

```text
object.attribute
→ Python checks descriptor logic
→ calls __get__, __set__, or __delete__ if available
```

Properties, methods, class methods, and static methods all rely on descriptor behavior.

## 65. How do you explain metaclasses in an interview?

A metaclass controls class creation.

```text
object is created by class
class is created by metaclass
default metaclass is type
```

Use metaclasses rarely. Most production problems can be solved with normal classes, decorators, or composition.

## Phase 3 Most Important Interview Areas

1. Composition vs inheritance

2. Polymorphism and duck typing

3. MRO and `super()`

4. `staticmethod`, `classmethod`, and `property`

5. `__new__` vs `__init__`

6. `__str__` vs `__repr__`

7. `__eq__` and `__hash__`

8. Callable and container-like objects

9. Python data model and protocols

10. Dataclasses, `field(default_factory=...)`, frozen dataclasses, and `__post_init__`

11. Type hints, `Optional`, `Union`, `Any`, `TypedDict`, `Protocol`, and `Generic`

12. Descriptor protocol and attribute access

13. Method binding

14. Metaclasses and class creation

15. Memory management, reference counting, weak references, and garbage collection

16. Mocking, patching, `side_effect`, `autospec`, and correct patch targets
