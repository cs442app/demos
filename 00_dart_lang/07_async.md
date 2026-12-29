# 07 — Asynchronous Programming

## Purpose
This file introduces `Future`, `async`/`await`, delayed work, error handling, and timers.

## Story of the code
`main()` has a `switch` used as a demo chooser. Only case `1` runs as written, so `asyncFunction1a()` starts and schedules work for two seconds later. The other functions remain available for changing the switch to `2`, `3`, or `4`.

## Important lines and concepts

### Futures
A `Future<int>` represents an integer that is not necessarily available yet. `Future.delayed` waits for a duration and then executes a callback:

```dart
Future<int> future =
    Future<int>.delayed(Duration(seconds: 2), () => 42);
future.then((result) => print(result));
```

`then` receives the successful result. `catchError` receives an error.

### `async` and `await`
An `async` function may pause at `await` while still allowing other work to run:

```dart
var result = await Future.delayed(Duration(seconds: 2), () => 42);
```

The value after `await` is the completed `Future` value, not the `Future` itself. Use `try/catch` around an awaited operation for readable error handling.

### Chaining and timers
Separate nested `.then` callbacks execute later operations step by step. Returning a future from `.then` creates a cleaner chain. `Timer.periodic` repeatedly calls a callback after a duration.

## Execution/data flow
In case `1`, `main()` prints “started,” calls `asyncFunction1a()`, which schedules a future and immediately prints “finishing.” After two seconds, the future completes and `then` prints `42`. Meanwhile, `main()` itself continues and prints “finishing” soon after the call, not after the future.

## Key terms
- **Future:** A value or error that will arrive later.
- **`async`:** Marks a function as able to use `await`.
- **`await`:** Waits for a future while the async function pauses.
- **Callback:** Code run later when a future or timer completes.
- **Timer:** A scheduled callback.
- **Error handling:** Responding to failures with `catchError` or `try/catch`.

## Common beginner mistakes
- Thinking an async call blocks all program execution.
- Using `await` outside an `async` function.
- Forgetting that `main()` must become `async` for a top-level await.
- Using a future's value by itself instead of waiting or using `then`.
- Forgetting `catchError` or `try/catch`.
- Starting an endless periodic timer in a short demo and not canceling it.

## Practice ideas
1. Change `switch (1)` to `switch (2)` and view the returned future's result.
2. Change to case `3` and compare `catchError` with `try/catch`.
3. Change to case `4` and cancel the periodic timer after it has ticked 3 times.
