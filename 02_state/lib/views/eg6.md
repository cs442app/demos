# `eg6.dart` Companion Note

## Purpose

This file introduces `provider`, which makes a `ChangeNotifier` available to many descendant widgets through the widget tree.

## Widget and state story

`App6` wraps its layout in `ChangeNotifierProvider<CountersModel>`.

The provider:

- creates `CountersModel` lazily,
- stores it in an inherited scope,
- disposes the model when the provider is removed.

The descendants are:

- `SumDisplay`: watches the whole model.
- `CounterDisplay`: selects one counter value.
- `Incrementer`: reads the model only when a button is pressed.

This separates model access from each widget's lifecycle.

## Execution flow

1. `ChangeNotifierProvider` creates `CountersModel` on first access.
2. `SumDisplay` calls `context.watch<CountersModel>()` and subscribes to model changes.
3. Each `CounterDisplay` calls `context.select` for only its own count.
4. Pressing `Incrementer` calls `context.read<CountersModel>()`.
5. `read` gets the model without registering the button for rebuild.
6. `increment` changes the map and calls `notifyListeners`.
7. `watch` and `select` rebuild only their dependent widgets.

## Important classes and parameters

- `ChangeNotifierProvider`: provides a `ChangeNotifier` to descendants.
- `context.watch<T>()`: listen and rebuild whenever the selected model changes.
- `context.select<T, R>(selector)`: listen only when the selector's result changes.
- `context.read<T>()`: get the model without listening.
- `DiagnosticableTreeMixin` and `debugFillProperties`: expose `counts` in the Flutter Widget Inspector.
- `_counts[index] ?? 0`: default missing counter values to `0`.
- `increment`: updates an entry and notifies listeners.

## Key terms

- **Provider:** a package that shares objects through the inherited widget system.
- **Inherited widget:** Flutter mechanism that makes ancestor data available below it.
- **watch:** subscribe to a model.
- **select:** subscribe to one derived value.
- **read:** one-time access without subscription.
- **Lazy creation:** creating an object only when first used.

## Common mistakes

- Using `context.watch` inside an event callback can create rebuild/listener mistakes; use `read` for callbacks.
- Calling `context.read` in `build` and expecting UI rebuilds is wrong.
- Selecting a broad value causes more rebuilds than necessary.
- Accessing the model outside a provider's descendant scope throws a provider-not-found error.
- Do not place the model mutation outside `notifyListeners`.

## Practice ideas

1. Change `watch` to `select` in `SumDisplay` and compare rebuild behavior.
2. Add a reset button that calls `context.read<CountersModel>().reset()`.
3. Add a third derived display, such as the largest counter.
4. Inspect the model's `counts` property in the Widget Inspector.
