# `eg3.dart` Companion Note

## Purpose

This file shows parent-managed state for **multiple counters**. One list stores three values, and the parent calculates their sum.

## Widget and state story

`_App3State` owns `List<int> _counters = [0, 0, 0]`. It passes each value and a callback to a generated pair of `CounterDisplay` and `Incrementer` widgets.

Each button belongs to one index:

- index `0` adds `1`
- index `1` adds `2`
- index `2` adds `3`

The sum is calculated with `_counters.sum`, provided by `package:collection/collection.dart`.

## Execution flow

1. `_counters` starts as `[0, 0, 0]`.
2. `build` displays `_counters.sum`.
3. `List.generate` creates a column for each index.
4. A callback closes over `i`, then calls `_incrementCounter(i, i + 1)` when pressed.
5. `_incrementCounter` uses `setState` to update `_counters[index]`.
6. Flutter rebuilds the text, displays, and sum.

## Important classes and parameters

- `_counters`: list of mutable counter values.
- `_counters[index]`: reads or updates one position.
- `_incrementCounter(int index, int inc)`: updates one counter by its index.
- `List.generate(length, generator)`: creates that many widget items.
- `_counters.sum`: sums all list values.
- `CounterDisplay.val`: receives one counter's value.
- `onPressed`: uses the callback to decouple the button from `_App3State`.

## Key terms

- **Index:** a list position, starting at `0`.
- **Closure:** a callback that captures a variable from the surrounding scope, such as `i`.
- **Decoupled child:** the button does not know how the counter is stored or updated.
- **Generated widgets:** widgets created during `build` rather than written one by one.

## Common mistakes

- Using an invalid index causes a range error.
- Capturing the wrong variable in a loop can send the wrong callback value.
- `setState` must surround both state modifications and not just the UI text.
- Updating one list item does not automatically update every display unless `build` is called again.

## Practice ideas

1. Make the number of counters configurable.
2. Add a reset button for all counters.
3. Add a largest-counter display.
4. Change the increment for each button to `[1, 5, 10]`.
