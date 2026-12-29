# cpu_hotspot.dart Companion Note

## Purpose
This file shows how a synchronous CPU loop can block the UI and how `compute()` moves it to an isolate.

## Flow
The Broken button calls `countPrimesSync()` directly. The Fixed button awaits `compute(countPrimesSync, 200000)`, then shows the result in a snackbar.

## Key APIs
- `countPrimesSync`: brute-force prime counting loop.
- `compute`: runs a top-level function in a background isolate.
- `async`/`await`: waits without blocking button handling.
- `ScaffoldMessenger`: displays the final result.

## Expected behavior
The Broken press may freeze briefly. The Fixed press keeps UI interaction responsive while the isolate counts primes.

## Common beginner mistakes
- Calling a synchronous heavy operation directly in `onPressed`.
- Passing a closure or instance method to `compute`; it needs a top-level-compatible function.
- Using an isolate for a tiny operation that has more setup cost than benefit.

## Practice ideas
- Increase the maximum number and compare jank.
- Add a loading indicator.
- Compare `compute` with a `Future` whose body performs no real work.
