# Phase 4: Async Python

[Back to main roadmap](../README.md)

This phase is about choosing the right execution model for concurrent work. It covers the GIL, threading, locks, multiprocessing, operating-system scheduling, async concepts, asyncio, and testing concurrent code.

By the end of this phase, you should be able to choose between threading, multiprocessing, and asyncio for real backend work, and test async or concurrent behavior without creating flaky tests.

## Modules Roadmap

| Module | Context |
|--------|---------|
| [Module 1: GIL](module-01-gil/README.md) | How the Global Interpreter Lock affects CPython threads, CPU-bound work, I/O-bound work, and parallelism choices. |
| [Module 2: Threading](module-02-threading/README.md) | How Python threads run I/O-bound work concurrently while sharing memory inside one process. |
| [Module 3: Locking and Race Conditions](module-03-locking-and-race-conditions/README.md) | How locks, semaphores, events, queues, and conditions protect shared state from concurrency bugs. |
| [Module 4: Multiprocessing](module-04-multiprocessing/README.md) | How separate processes bypass the GIL for CPU-bound work using process pools, queues, pipes, and IPC. |
| [Module 5: Multiprogramming](module-05-multiprogramming/README.md) | How the operating system schedules programs and processes while sharing CPU, memory, and I/O resources. |
| [Module 6: Asynchronous Programming Concepts](module-06-asynchronous-programming-concepts/README.md) | How async programming handles many waiting I/O tasks with coroutines, event loops, timeouts, and cancellation. |
| [Module 7: Asyncio](module-07-asyncio/README.md) | How asyncio schedules coroutines with tasks, futures, queues, locks, semaphores, async iterators, and executors. |
| [Module 8: Testing Async and Concurrent Code](module-08-testing-async-and-concurrent-code/README.md) | How to test coroutines, cancellation, timeouts, locks, race-sensitive logic, and concurrent retry behavior. |

## Production Scenarios

## 1. Choosing Threads for Blocking I/O

**Production Scenario**

Threads are useful when work spends most of its time waiting on files, network calls, database drivers, or legacy SDKs.

**Example**

```python
from concurrent.futures import ThreadPoolExecutor
from time import sleep


def fetch_user(user_id: int) -> str:
    sleep(1)
    return f"user-{user_id}"


with ThreadPoolExecutor(max_workers=3) as executor:
    results = list(executor.map(fetch_user, [101, 102, 103]))

print(results)
```

**Explanation**

The GIL limits CPU-bound Python threads, but I/O-bound threads can still improve throughput because waiting operations often release the GIL.

## 2. Protecting Shared State with Locks

**Production Scenario**

Shared counters, in-memory caches, connection state, and job progress values can be corrupted when multiple threads update them at the same time.

**Example**

```python
from threading import Lock, Thread

counter = 0
lock = Lock()


def increment() -> None:
    global counter
    for _ in range(10_000):
        with lock:
            counter += 1


threads = [Thread(target=increment) for _ in range(4)]

for thread in threads:
    thread.start()

for thread in threads:
    thread.join()

print(counter)
```

**Explanation**

A lock protects the critical section. The GIL does not replace application-level locks because operations like read-modify-write are not safe as business invariants.

## 3. Coordinating Worker Threads with a Queue

**Production Scenario**

Producer-consumer workflows need safe communication between workers, especially for background jobs and batch processing.

**Example**

```python
from queue import Queue
from threading import Thread

queue = Queue()


def worker() -> None:
    while True:
        item = queue.get()
        if item is None:
            queue.task_done()
            break

        print(f"processed {item}")
        queue.task_done()


thread = Thread(target=worker)
thread.start()

queue.put("job-1")
queue.put(None)

queue.join()
thread.join()
```

**Explanation**

`Queue` handles thread-safe communication and helps avoid manual locking around shared work lists.

## 4. Using Multiprocessing for CPU-Bound Work

**Production Scenario**

CPU-heavy scoring, image processing, data transformation, and report generation can use multiple processes to bypass the GIL.

**Example**

```python
from concurrent.futures import ProcessPoolExecutor


def square(number: int) -> int:
    return number * number


if __name__ == "__main__":
    with ProcessPoolExecutor() as executor:
        results = list(executor.map(square, [1, 2, 3, 4]))

    print(results)
```

**Explanation**

Each process has its own Python interpreter and memory space. Use the `__main__` guard so process spawning works correctly across platforms.

## 5. Running Independent Programs with `subprocess`

**Production Scenario**

Some systems coordinate multiple programs, shell tools, data processors, or child services from Python.

**Example**

```python
from subprocess import run

result = run(
    ["python", "-c", "print('child process completed')"],
    capture_output=True,
    text=True,
    check=True,
)

print(result.stdout.strip())
```

**Explanation**

Multiprogramming is about multiple programs sharing operating-system resources. `subprocess` starts another program and lets Python collect its result.

## 6. Running Concurrent Async I/O with `asyncio.gather`

**Production Scenario**

Async code is useful for many concurrent network calls, WebSocket clients, async workers, and long-lived I/O tasks.

**Example**

```python
import asyncio


async def fetch_resource(name: str) -> str:
    await asyncio.sleep(1)
    return f"{name} loaded"


async def main() -> None:
    results = await asyncio.gather(
        fetch_resource("profile"),
        fetch_resource("settings"),
        fetch_resource("orders"),
    )
    print(results)


asyncio.run(main())
```

**Explanation**

`asyncio.gather()` lets multiple coroutines make progress while each one waits. It does not make CPU-bound Python code parallel.

## 7. Applying Backpressure with a Semaphore

**Production Scenario**

APIs, databases, queues, and third-party services often need concurrency limits to prevent overload and rate-limit failures.

**Example**

```python
import asyncio

limit = asyncio.Semaphore(2)


async def call_api(item: str) -> None:
    async with limit:
        await asyncio.sleep(1)
        print(f"sent {item}")


async def main() -> None:
    await asyncio.gather(*(call_api(item) for item in ["a", "b", "c", "d"]))


asyncio.run(main())
```

**Explanation**

A semaphore limits how many coroutines enter a section at the same time. This is a common backpressure pattern.

## 8. Testing Async Code Without Flaky Sleeps

**Production Scenario**

Async and concurrent tests should avoid random sleep timing because they can pass locally and fail in CI.

**Example**

```python
import asyncio
import pytest


async def load_value() -> int:
    await asyncio.sleep(0)
    return 42


@pytest.mark.asyncio
async def test_load_value() -> None:
    assert await load_value() == 42
```

**Explanation**

Async tests should await the behavior directly, use deterministic synchronization, and test timeouts or cancellation explicitly.

## 9. Avoiding Threads for CPU-Heavy Python Work

**Production Scenario**

A CPU-heavy calculation is moved to threads, but throughput does not improve because the GIL allows only one thread to execute Python bytecode at a time.

**Example**

```python
from concurrent.futures import ThreadPoolExecutor


def cpu_heavy(number: int) -> int:
    total = 0
    for value in range(number):
        total += value * value
    return total


with ThreadPoolExecutor(max_workers=4) as executor:
    results = list(executor.map(cpu_heavy, [1_000_000] * 4))

print(results)
```

**Explanation**

Threads are usually not the right choice for CPU-bound pure Python code. Use multiprocessing, native extensions, vectorized libraries, or move heavy work to a separate service.

## 10. Using ThreadPoolExecutor for Legacy Blocking SDKs

**Production Scenario**

A service is mostly async, but one legacy SDK is blocking and has no async version.

**Example**

```python
import asyncio
from concurrent.futures import ThreadPoolExecutor
from time import sleep


def blocking_sdk_call(user_id: int) -> str:
    sleep(1)
    return f"user-{user_id}"


async def main() -> None:
    loop = asyncio.get_running_loop()

    with ThreadPoolExecutor(max_workers=3) as pool:
        result = await loop.run_in_executor(pool, blocking_sdk_call, 101)

    print(result)


asyncio.run(main())
```

**Explanation**

`run_in_executor()` prevents blocking the event loop while still allowing you to use blocking libraries.

## 11. Avoiding Blocking Calls Inside Async Code

**Production Scenario**

An async API becomes slow because it calls blocking functions directly inside coroutines.

**Bad Example**

```python
import asyncio
from time import sleep


async def handler() -> None:
    sleep(2)
    print("done")


asyncio.run(handler())
```

**Better Example**

```python
import asyncio


async def handler() -> None:
    await asyncio.sleep(2)
    print("done")


asyncio.run(handler())
```

**Explanation**

Blocking calls freeze the event loop. In async code, use async-compatible libraries or move blocking work to an executor.

## 12. Handling Async Timeouts

**Production Scenario**

External APIs, databases, or long-running tasks should not wait forever.

**Example**

```python
import asyncio


async def slow_call() -> str:
    await asyncio.sleep(5)
    return "done"


async def main() -> None:
    try:
        result = await asyncio.wait_for(slow_call(), timeout=1)
        print(result)
    except asyncio.TimeoutError:
        print("timed out")


asyncio.run(main())
```

**Explanation**

Timeouts protect services from hanging requests and resource exhaustion.

## 13. Handling Cancellation Safely

**Production Scenario**

A user disconnects, a timeout happens, or a deployment shuts down a task. The coroutine must clean up correctly.

**Example**

```python
import asyncio


async def worker() -> None:
    try:
        while True:
            await asyncio.sleep(1)
            print("working")
    except asyncio.CancelledError:
        print("cleanup before cancellation")
        raise


async def main() -> None:
    task = asyncio.create_task(worker())
    await asyncio.sleep(2)
    task.cancel()

    try:
        await task
    except asyncio.CancelledError:
        print("task cancelled")


asyncio.run(main())
```

**Explanation**

Cancellation is normal in async systems. Catch `CancelledError` only to clean up, then re-raise it.

## 14. Running Background Async Tasks

**Production Scenario**

A service starts multiple independent async operations and waits for them later.

**Example**

```python
import asyncio


async def send_metric(name: str) -> None:
    await asyncio.sleep(1)
    print(f"metric sent: {name}")


async def main() -> None:
    task = asyncio.create_task(send_metric("request_count"))

    print("request processing continues")

    await task


asyncio.run(main())
```

**Explanation**

`create_task()` schedules a coroutine to run concurrently. Always keep track of tasks and handle exceptions.

## 15. Using Async Queues for Producer-Consumer Work

**Production Scenario**

Async producers and consumers need safe communication without blocking the event loop.

**Example**

```python
import asyncio


async def producer(queue: asyncio.Queue[str]) -> None:
    for item in ["job-1", "job-2", "job-3"]:
        await queue.put(item)

    await queue.put("STOP")


async def consumer(queue: asyncio.Queue[str]) -> None:
    while True:
        item = await queue.get()

        if item == "STOP":
            queue.task_done()
            break

        print(f"processed {item}")
        queue.task_done()


async def main() -> None:
    queue: asyncio.Queue[str] = asyncio.Queue()

    await asyncio.gather(
        producer(queue),
        consumer(queue),
    )


asyncio.run(main())
```

**Explanation**

`asyncio.Queue` is useful for async producer-consumer workflows, workers, crawlers, and streaming pipelines.

## 16. Using Async Locks for Shared Async State

**Production Scenario**

Multiple coroutines update shared in-memory state and need coordination.

**Example**

```python
import asyncio

counter = 0
lock = asyncio.Lock()


async def increment() -> None:
    global counter

    async with lock:
        current = counter
        await asyncio.sleep(0)
        counter = current + 1


async def main() -> None:
    await asyncio.gather(*(increment() for _ in range(100)))
    print(counter)


asyncio.run(main())
```

**Explanation**

Even in single-threaded async code, race conditions can happen when coroutines yield control between read and write operations.

## 17. Using Async Iterators for Streaming Data

**Production Scenario**

A service receives streaming data from a socket, file-like API, or paginated async client.

**Example**

```python
import asyncio


class AsyncCounter:
    def __init__(self, limit: int):
        self.current = 0
        self.limit = limit

    def __aiter__(self):
        return self

    async def __anext__(self):
        if self.current >= self.limit:
            raise StopAsyncIteration

        await asyncio.sleep(0)
        self.current += 1
        return self.current


async def main() -> None:
    async for value in AsyncCounter(3):
        print(value)


asyncio.run(main())
```

**Explanation**

Async iterators allow streaming data one item at a time without blocking the event loop.

## 18. Using Async Context Managers for Resources

**Production Scenario**

Async resources such as clients, connections, sessions, and locks need setup and cleanup.

**Example**

```python
import asyncio


class AsyncClient:
    async def __aenter__(self):
        print("open client")
        return self

    async def __aexit__(self, exc_type, exc_value, traceback):
        print("close client")

    async def fetch(self):
        await asyncio.sleep(0)
        return "data"


async def main() -> None:
    async with AsyncClient() as client:
        print(await client.fetch())


asyncio.run(main())
```

**Explanation**

Async context managers use `__aenter__` and `__aexit__` for async setup and cleanup.

## 19. Avoiding Deadlocks with Locks

**Production Scenario**

Two threads acquire locks in different order and block each other forever.

**Bad Example**

```python
from threading import Lock

lock_a = Lock()
lock_b = Lock()


def task_one():
    with lock_a:
        with lock_b:
            pass


def task_two():
    with lock_b:
        with lock_a:
            pass
```

**Explanation**

Always acquire multiple locks in a consistent order. Keep critical sections small and avoid holding locks during slow I/O.

## 20. Using Events for Coordination

**Production Scenario**

One thread or coroutine must wait until another part of the system signals readiness.

**Example**

```python
from threading import Event, Thread
from time import sleep

ready = Event()


def worker():
    print("waiting")
    ready.wait()
    print("started")


thread = Thread(target=worker)
thread.start()

sleep(1)
ready.set()

thread.join()
```

**Explanation**

An event is useful for startup coordination, graceful shutdown, and signaling state changes.

## 21. Graceful Shutdown for Worker Processes

**Production Scenario**

A process pool or worker system must stop cleanly during deployment or shutdown.

**Example**

```python
from multiprocessing import Process, Event
from time import sleep


def worker(stop_event: Event) -> None:
    while not stop_event.is_set():
        print("working")
        sleep(1)

    print("shutdown cleanly")


if __name__ == "__main__":
    stop_event = Event()
    process = Process(target=worker, args=(stop_event,))

    process.start()
    sleep(2)
    stop_event.set()
    process.join()
```

**Explanation**

Graceful shutdown prevents partial work, corrupted output, and orphaned processes.

## 22. Understanding Process Memory Isolation

**Production Scenario**

A variable changed in one process does not update the same variable in the parent process.

**Example**

```python
from multiprocessing import Process

counter = 0


def update_counter():
    global counter
    counter += 1
    print("child:", counter)


if __name__ == "__main__":
    process = Process(target=update_counter)
    process.start()
    process.join()

    print("parent:", counter)
```

**Explanation**

Processes do not share normal memory. Use queues, pipes, shared memory, databases, or external stores for communication.

## 23. Avoiding Pickling Problems in Multiprocessing

**Production Scenario**

A process pool fails because the function or argument cannot be pickled.

**Bad Example**

```python
from concurrent.futures import ProcessPoolExecutor


def main():
    def nested_function(x):
        return x * x

    with ProcessPoolExecutor() as executor:
        # This may fail because nested functions are not easily picklable
        list(executor.map(nested_function, [1, 2, 3]))
```

**Better Example**

```python
from concurrent.futures import ProcessPoolExecutor


def square(x):
    return x * x


if __name__ == "__main__":
    with ProcessPoolExecutor() as executor:
        print(list(executor.map(square, [1, 2, 3])))
```

**Explanation**

Multiprocessing usually needs picklable top-level functions and serializable arguments.

## 24. Avoiding Unbounded Concurrency

**Production Scenario**

A service creates thousands of tasks at once and overloads memory, database connections, or third-party APIs.

**Bad Example**

```python
import asyncio


async def call_api(item):
    await asyncio.sleep(1)


async def main():
    await asyncio.gather(*(call_api(item) for item in range(100_000)))


asyncio.run(main())
```

**Better Example**

```python
import asyncio

semaphore = asyncio.Semaphore(100)


async def call_api(item):
    async with semaphore:
        await asyncio.sleep(1)


async def main():
    await asyncio.gather(*(call_api(item) for item in range(1000)))


asyncio.run(main())
```

**Explanation**

Concurrency must be bounded. Use semaphores, queues, worker pools, and rate limits.

## 25. Testing Race-Sensitive Logic

**Production Scenario**

A bug appears only under concurrent execution, so tests must force the risky path deterministically.

**Example**

```python
import asyncio
import pytest


class Counter:
    def __init__(self):
        self.value = 0
        self.lock = asyncio.Lock()

    async def increment(self):
        async with self.lock:
            current = self.value
            await asyncio.sleep(0)
            self.value = current + 1


@pytest.mark.asyncio
async def test_counter_increment():
    counter = Counter()

    await asyncio.gather(*(counter.increment() for _ in range(10)))

    assert counter.value == 10
```

**Explanation**

Race-sensitive tests should use deterministic synchronization instead of relying on random timing.

## 26. Testing Timeouts

**Production Scenario**

A service should fail fast when an async dependency is too slow.

**Example**

```python
import asyncio
import pytest


async def slow_dependency():
    await asyncio.sleep(10)


@pytest.mark.asyncio
async def test_timeout():
    with pytest.raises(asyncio.TimeoutError):
        await asyncio.wait_for(slow_dependency(), timeout=0.01)
```

**Explanation**

Timeout tests should use explicit timeout behavior instead of arbitrary sleeps.

## 27. Testing Cancellation Cleanup

**Production Scenario**

When a task is cancelled, cleanup should still happen.

**Example**

```python
import asyncio
import pytest


async def worker(state):
    try:
        await asyncio.sleep(10)
    except asyncio.CancelledError:
        state["cleaned"] = True
        raise


@pytest.mark.asyncio
async def test_cancellation_cleanup():
    state = {"cleaned": False}

    task = asyncio.create_task(worker(state))
    await asyncio.sleep(0)

    task.cancel()

    with pytest.raises(asyncio.CancelledError):
        await task

    assert state["cleaned"] is True
```

**Explanation**

Cancellation is part of normal async control flow and should be tested explicitly.

## 28. Choosing the Correct Execution Model

**Production Scenario**

A backend team must decide how to process many tasks efficiently.

**Example**

```text
Blocking I/O with sync SDKs     → threading
CPU-heavy Python computation    → multiprocessing
High-concurrency async I/O      → asyncio
Independent external programs   → subprocess / multiprogramming
```

**Explanation**

The best execution model depends on whether the bottleneck is CPU, blocking I/O, async I/O, or external program coordination.

## Interview Follow-ups

## 1. Why does the GIL exist?

The GIL protects CPython internals by allowing only one thread to execute Python bytecode at a time. It simplifies reference counting and interpreter state management, but it limits CPU-bound thread parallelism.

## 2. Does the GIL mean Python cannot do concurrency?

No. Python can still do concurrency with threads, processes, and asyncio. The GIL mainly limits CPU-bound parallel execution in CPython threads.

```text
Threading       → concurrent I/O
Multiprocessing → CPU parallelism
Asyncio         → cooperative I/O concurrency
```

## 3. When should you choose threading, multiprocessing, or asyncio?

Use threading for blocking I/O with synchronous libraries, multiprocessing for CPU-bound work that needs true parallelism, and asyncio for high-concurrency I/O when libraries support non-blocking async APIs.

## 4. What is the difference between concurrency and parallelism?

Concurrency means handling multiple tasks during overlapping time periods. Parallelism means executing multiple tasks at the exact same time on multiple CPU cores.

```text
Concurrency → many tasks in progress
Parallelism → many tasks executing simultaneously
```

## 5. What is a race condition?

A race condition happens when the result depends on timing between concurrent tasks. If two threads or coroutines update shared state without coordination, one update can overwrite or corrupt another.

## 6. Why is the GIL not enough to prevent race conditions?

The GIL protects interpreter internals, not application-level invariants.

```python
counter += 1
```

This operation involves reading, modifying, and writing. Another thread can interfere between steps.

## 7. What is a critical section?

A critical section is code that accesses shared state and must not be executed by multiple workers at the same time.

```python
with lock:
    counter += 1
```

Locks protect critical sections.

## 8. What is the difference between `Lock`, `RLock`, and `Semaphore`?

`Lock` allows one thread into a critical section. `RLock` allows the same thread to acquire the lock multiple times. `Semaphore` allows a fixed number of concurrent users.

## 9. What is a deadlock?

A deadlock happens when two or more workers wait forever for each other to release resources.

```text
Thread A holds Lock 1 and waits for Lock 2
Thread B holds Lock 2 and waits for Lock 1
```

Avoid deadlocks by using consistent lock ordering and small critical sections.

## 10. What is starvation?

Starvation happens when one task waits too long because other tasks keep getting resources first.

Example:

```text
High-priority tasks continuously run
Low-priority task never gets CPU or lock access
```

## 11. What is thread safety?

Thread safety means code behaves correctly when accessed by multiple threads.

```python
from queue import Queue

queue = Queue()
```

Thread-safe structures like `Queue` reduce manual locking needs.

## 12. What is `ThreadPoolExecutor`?

`ThreadPoolExecutor` manages a pool of worker threads.

```python
from concurrent.futures import ThreadPoolExecutor

with ThreadPoolExecutor(max_workers=5) as executor:
    results = list(executor.map(str, [1, 2, 3]))
```

It is useful for blocking I/O tasks.

## 13. Why is `Queue` useful in threaded code?

`Queue` provides thread-safe producer-consumer communication.

```python
from queue import Queue

queue = Queue()
queue.put("job")
print(queue.get())
```

It avoids manually locking around shared job lists.

## 14. Why does multiprocessing bypass the GIL?

Each process has its own Python interpreter and its own GIL. Multiple processes can run Python bytecode on different CPU cores.

## 15. Why does multiprocessing require pickling?

Processes do not share normal Python memory, so arguments and results must be transferred between processes. Python commonly serializes that data with pickle, which can add overhead and restrict what can be passed.

## 16. What is IPC?

IPC means Inter-Process Communication. It allows processes to exchange data.

Examples:

```text
Queue
Pipe
shared memory
sockets
files
databases
message brokers
```

## 17. What is the difference between a program and a process?

A program is the code stored on disk. A process is a running instance of that program with its own memory, file descriptors, environment, and operating-system scheduling state.

## 18. What is context switching?

Context switching happens when the operating system pauses one running task and resumes another.

```text
save current task state
load another task state
continue execution
```

Too much context switching can reduce performance.

## 19. What is asynchronous programming?

Asynchronous programming allows a task to pause while waiting for I/O and lets other tasks make progress.

```python
async def fetch():
    await network_call()
```

It is useful for high-concurrency I/O workloads.

## 20. What is non-blocking I/O?

Non-blocking I/O lets a program start an I/O operation without blocking the entire execution thread until it finishes.

In asyncio, this allows one event loop to manage many waiting tasks.

## 21. What is a coroutine?

A coroutine is an awaitable object created by calling an `async def` function.

```python
async def hello():
    return "hello"


coro = hello()
```

The coroutine does not run fully until awaited or scheduled.

## 22. What is the difference between a coroutine and a task?

A coroutine is an awaitable object created by calling an `async def` function. A task schedules a coroutine on the event loop so it can run concurrently with other tasks.

```python
task = asyncio.create_task(coro())
```

## 23. What is an event loop?

The event loop schedules and runs async tasks, manages I/O readiness, handles timers, and resumes coroutines when awaited operations complete.

```python
asyncio.run(main())
```

`asyncio.run()` creates and runs an event loop for the main coroutine.

## 24. What does `await` do?

`await` pauses the current coroutine until the awaited operation completes and gives control back to the event loop.

```python
result = await fetch_data()
```

It allows other tasks to run while waiting.

## 25. What is `asyncio.gather()`?

`asyncio.gather()` runs multiple awaitables concurrently and collects their results.

```python
results = await asyncio.gather(task1(), task2())
```

If one task fails, error handling behavior must be designed carefully.

## 26. What is `asyncio.create_task()`?

`create_task()` schedules a coroutine to run concurrently.

```python
task = asyncio.create_task(send_metric())
await task
```

Always keep a reference to important tasks and handle exceptions.

## 27. What is an asyncio Future?

A Future represents a result that may be available later.

```text
Future → low-level placeholder for future result
Task   → Future-like wrapper around a coroutine
```

Most application code uses tasks more than raw futures.

## 28. What is cancellation in asyncio?

Cancellation requests a task to stop by injecting `CancelledError`.

```python
task.cancel()
```

A coroutine should clean up and re-raise `CancelledError`.

## 29. Why should `CancelledError` usually be re-raised?

If cancellation is swallowed, the caller may think the task completed successfully.

```python
except asyncio.CancelledError:
    cleanup()
    raise
```

Re-raising preserves correct cancellation behavior.

## 30. What is a timeout in asyncio?

A timeout limits how long an operation can run.

```python
await asyncio.wait_for(operation(), timeout=2)
```

Timeouts prevent stuck tasks and resource exhaustion.

## 31. What is backpressure?

Backpressure is controlling the rate of work so the system does not overload downstream resources.

Examples:

```text
semaphores
bounded queues
rate limits
worker pools
timeouts
```

## 32. How does `asyncio.Semaphore` help?

It limits concurrent access to a section of async code.

```python
async with semaphore:
    await call_api()
```

Use it to protect APIs, databases, and external systems from overload.

## 33. What is `asyncio.Queue`?

`asyncio.Queue` is an async-safe queue for producer-consumer workflows.

```python
await queue.put("job")
job = await queue.get()
```

It helps coordinate async workers.

## 34. What is an async context manager?

An async context manager uses `async with` and supports async setup/cleanup.

```python
async with client:
    await client.fetch()
```

It uses `__aenter__` and `__aexit__`.

## 35. What is an async iterator?

An async iterator supports `async for`.

```python
async for item in stream:
    print(item)
```

It is useful for async streams, sockets, paginated APIs, and message consumers.

## 36. Why should blocking calls be avoided inside async code?

Blocking calls stop the event loop and prevent other coroutines from running.

Bad:

```python
time.sleep(1)
```

Better:

```python
await asyncio.sleep(1)
```

## 37. How can you call blocking code from async code safely?

Use an executor.

```python
loop = asyncio.get_running_loop()
result = await loop.run_in_executor(None, blocking_function)
```

This keeps the event loop responsive.

## 38. What is `run_in_executor()`?

`run_in_executor()` runs blocking code in a thread or process executor and returns an awaitable result.

It is useful when async code must call synchronous libraries.

## 39. What is the difference between `asyncio.sleep()` and `time.sleep()`?

`asyncio.sleep()` yields control to the event loop.

`time.sleep()` blocks the current thread.

Use `asyncio.sleep()` inside async code.

## 40. What is graceful shutdown?

Graceful shutdown means stopping work safely.

Checklist:

```text
stop accepting new work
finish or cancel running tasks
release locks and resources
close clients/connections
flush logs/metrics
exit cleanly
```

## 41. What are common async production bugs?

Common bugs include:

```text
blocking event loop
unbounded tasks
missing timeouts
swallowed cancellation
forgotten awaits
race conditions
unhandled task exceptions
overloaded downstream services
```

## 42. How do you avoid flaky async and concurrent tests?

Avoid guessing with sleeps. Await real completion signals, use queues, events, locks, timeouts, controlled mocks, and deterministic inputs so the test checks behavior instead of timing luck.

## 43. How do you test a coroutine?

Use `pytest.mark.asyncio` and `await` the coroutine.

```python
import pytest


@pytest.mark.asyncio
async def test_async_function():
    result = await async_function()
    assert result == "ok"
```

## 44. How do you test timeout behavior?

Use `asyncio.wait_for()` with a small controlled timeout.

```python
with pytest.raises(asyncio.TimeoutError):
    await asyncio.wait_for(slow_call(), timeout=0.01)
```

## 45. How do you test cancellation behavior?

Create a task, cancel it, await it, and assert cleanup behavior.

```python
task = asyncio.create_task(worker())
task.cancel()
```

Cancellation tests should check that resources are cleaned up correctly.

## 46. How do you test race-sensitive logic?

Use deterministic synchronization like locks, queues, barriers, or events instead of random sleeps.

```python
await asyncio.gather(*(worker() for _ in range(10)))
```

Assert final state and failure boundaries.

## 47. Threading vs asyncio?

Threading uses OS threads and works well with blocking synchronous I/O.

Asyncio uses cooperative multitasking in an event loop and works well with async-compatible I/O libraries.

## 48. Multiprocessing vs threading?

Threading shares memory inside one process but is limited by the GIL for CPU-bound Python code.

Multiprocessing uses separate processes, bypasses the GIL, but has higher memory and serialization overhead.

## 49. Asyncio vs multiprocessing?

Asyncio improves I/O concurrency in one process. Multiprocessing improves CPU parallelism across processes.

Use asyncio for many waiting I/O tasks. Use multiprocessing for CPU-heavy work.

## 50. How do you choose the right execution model in production?

Choose based on bottleneck.

```text
Blocking I/O      → threading
Async I/O         → asyncio
CPU-bound Python  → multiprocessing
External programs → subprocess
Shared state      → locks/queues
High fan-out I/O  → asyncio with backpressure
```

The goal is not to use the most advanced model. The goal is to choose the safest and most efficient model for the workload.

## Phase 4 Most Important Interview Areas

1. GIL and its impact on CPU-bound threads

2. Threading for I/O-bound work

3. Race conditions and critical sections

4. `Lock`, `RLock`, `Semaphore`, `Event`, and `Queue`

5. Deadlock, starvation, and thread safety

6. Multiprocessing for CPU-bound work

7. Process memory isolation and IPC

8. Pickling overhead in multiprocessing

9. Program vs process and operating-system scheduling

10. Concurrency vs parallelism

11. Blocking vs non-blocking I/O

12. Coroutine vs task vs future

13. Event loop and `await`

14. `asyncio.gather()` and `create_task()`

15. Timeout and cancellation handling

16. Backpressure with semaphores and queues

17. Avoiding blocking calls inside async code

18. `run_in_executor()` for blocking libraries

19. Async context managers and async iterators

20. Testing async and concurrent code without flaky sleeps