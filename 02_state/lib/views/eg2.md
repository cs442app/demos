# `eg2.md` Companion Note

## Purpose

This file shows **parent-managed state**. `_App2State` owns `_counter`, and child widgets display or mutate that shared value through constructor callbacks.

## Widget and state story

The app widget:

- `_App2State` creates a mutable `_counter`.
- `CounterDisplay` receives the current value for display.
- `Incrementer` receives a label and a callback.
- `_incrementCounter` changes `_counter` and calls `setState`.

This is “lifting state up”: the parent, rather than the button child, owns the changing data.

## Execution flow

1. `_App2State` starts `_counter` at `0`.
2. `build` passes `_counter` to `CounterDisplay`.
3. It creates three `Incrementer` buttons with callbacks for 1, 2, and 3.
4. Pressing `+2` calls `_incrementCounter(2)`.
5. `setState` runs `_counter += 2`.
6. Flutter rebuilds `_App2State`.
7. `CounterDisplay` receives the new value and updates.

## Important classes and parameters

- `App2 extends StatefulWidget`: configuration type for the stateful example.
- `_App2State`: State object that owns mutable `_counter`.
- `CounterDisplay.val`: value to display.
- `Incrementer.label`: text shown on the button.
- `Incrementer.onPressed`: `VoidCallback?`, a function with no required parameters and no return value.
- `label ?? 'Increment'`: uses the fallback text if `label` is `null`.
- `setState`: marks the state change and schedules a rebuild.

## Key terms

- **Callback:** a function passed to another object for later use.
- **Lifted state:** state moved to a common parent of widgets that need it.
- **VoidCallback:** a callback that returns no value.
- **Rebuild:** Flutter calls `build` again to create new widget objects.

## Common mistakes

- Calling `_counter += inc` directly without `setState` leaves the displayed UI stale.
- Putting long or unrelated work inside `setState`; put only the state change inside it.
- Passing a callback that changes state in a child without lifting the data can lose or duplicate state.
- Making `CounterDisplay` `StatefulWidget` is unnecessary because it just receives a value.

## Practice ideas

1. Add a `-1` button.
2. Add a reset button that sets `_counter` to `0`.
3. Prevent `_counter` from going below `0`.
4. Add a large increment button and test callback values.
