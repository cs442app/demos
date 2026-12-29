# memleak.dart Companion Note

## Purpose
This file demonstrates unbounded list growth and the fix for canceling timers and limiting retained data.

## Flow
The Broken app creates a timer and adds a random string every 100 ms but never cancels it or limits the list. The Fixed app inserts a new item, removes the oldest once the list exceeds 1000, and cancels the timer in `dispose()`.

## Key APIs
- `Timer.periodic`: creates recurring work.
- `setState`: rebuilds after list updates.
- `ListView.builder`: displays the growing list.
- `dispose`: releases resources when a State is removed.
- `_timer?.cancel()`: stops recurring callbacks.

## Expected behavior
The Broken heap continues growing. The Fixed heap should stabilize near the 1000-item bound after garbage collection.

## Common beginner mistakes
- Forgetting `dispose()` for timers, controllers, or subscriptions.
- Limiting UI item count without limiting retained state.
- Holding a timer callback that references a disposed State.

## Practice ideas
- Lower the maximum size and observe behavior.
- Add an explicit stop button.
- Replace random strings with a model that holds more data.
