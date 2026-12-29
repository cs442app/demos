# rebuilds.dart Companion Note

## Purpose
This file contrasts rebuilding an entire app on a timer with rebuilding only the changing text.

## Flow
The Broken state calls `setState()` every 8 ms, rebuilding all descendants. The Fixed app stores the counter in `ValueNotifier<int>` and uses `ValueListenableBuilder` around only the Text.

## Key APIs
- `Timer.periodic`: repeatedly updates a value.
- `setState`: rebuilds the State's subtree.
- `ValueNotifier`: exposes a small mutable value.
- `ValueListenableBuilder`: rebuilds only its builder subtree.
- `dispose` and `cancel`: stop the timer.

## Expected behavior
Both counters visibly tick. The Fixed app rebuilds the Text only, while the rest of the app tree is reusable.

## Common beginner mistakes
- Calling `setState()` around state that only one leaf widget uses.
- Forgetting to cancel timers.
- Creating a notifier in `build()` instead of a reusable field or State lifecycle.

## Practice ideas
- Add another expensive constant widget and compare frame charts.
- Change the timer interval to 16 ms.
- Recreate the Fixed example using `AnimatedBuilder`.
