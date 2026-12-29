# `eg5.dart` Companion Note

## Purpose

This file uses a more complex `ChangeNotifier` model to share three counters between the sum display and generated counter values.

## Widget and state story

`CountersModel` stores counters in `Map<int, int> _counts`. It has:

- `sum`: sum of all map values.
- `getCount(index)`: returns a stored value or `0`.
- `increment(index, inc)`: updates one entry and notifies listeners.

`App5` owns the model inside `_App5State`. `ListenableBuilder` listens to it and rebuilds the sum and three text values.

The three buttons call model methods directly. The buttons do not receive or store the counters.

## Execution flow

1. `_App5State` creates `CountersModel`.
2. `ListenableBuilder` listens to the model.
3. The builder displays the sum and each counter.
4. A button calls `_counters.increment(index, increment)`.
5. The model updates `_counts[index]`.
6. `notifyListeners` rebuilds the listening builder.
7. `sum` and `getCount` read the updated model.

## Important classes and parameters

- `Map<int, int>`: associates a list-like index with a counter value.
- `_counts[index] ?? 0`: defaults missing map entries to `0`.
- `_counts.values.sum`: package collection extension that sums map values.
- `getCount(index)`: safe access helper.
- `List.generate(3, ...)`: creates three displayed counters.
- `ListenableBuilder`: rebuild callback for model notifications.

## Key terms

- **Map:** key/value storage. Here index is the key and count is the value.
- **Getter:** a property-like read method, declared with `get`.
- **Shared model:** data accessed by more than one area of the UI.
- **Notification:** a signal from `ChangeNotifier` that listeners may rebuild.

## Common mistakes

- Forgetting `notifyListeners` after changing `_counts`.
- Assuming a missing map key has a stored value; `getCount` supplies `0`.
- Mutating `_counts` outside model methods makes notification and debugging harder.
- Not keeping the index and button label consistent.

## Practice ideas

1. Replace the fixed `List.generate(3)` with `_counters.count`.
2. Add a method that resets every counter.
3. Add a maximum-count display.
4. Have two widgets read the model independently.
