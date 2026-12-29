# `eg4.dart` Companion Note

## Purpose

This file moves counter data into a model class using `ChangeNotifier` and rebuilds only a listening widget with `ListenableBuilder`.

## Widget and state story

`App4` is a `StatefulWidget` even though it never calls `setState`. It owns `CounterModel`, because `_counter` belongs to `_App4State` for the lifetime of the widget.

`CounterModel` stores `_count` and extends `ChangeNotifier` by mixing in `ChangeNotifier` behavior:

- `count` exposes the private value.
- `increment` changes `_count`.
- `notifyListeners` tells listeners to rebuild.

`ListenableBuilder` listens to `_counter`. Only its rebuilt subtree updates when notified.

## Execution flow

1. `_App4State` creates `CounterModel`.
2. `ListenableBuilder` registers `_counter` as its listenable.
3. The button calls `_counter.increment(1)`.
4. `_count` changes and `notifyListeners()` runs.
5. The builder callback creates a new `Text` with the updated count.

## Important classes and parameters

- `CounterModel with ChangeNotifier`: model with notification behavior.
- `_count`: private stored value.
- `count`: read-only public getter.
- `notifyListeners`: sends change notifications.
- `ListenableBuilder.listenable`: object to observe.
- `ListenableBuilder.builder`: callback that builds the listening subtree.
- `Widget? child`: optional reusable child not rebuilt by the callback.

## Why this example is stateful

Although `setState` is not used, `_App4State` owns `_counter` as an object that must survive rebuilds. A plain stateless `App4` would create a new model every time it rebuilt.

## Key terms

- **Model:** a class that stores and changes application data.
- **ChangeNotifier:** a model that can notify listening widgets.
- **Listener:** an object that receives notifications.
- **Builder pattern:** a widget receives a callback that constructs part of the UI.

## Common mistakes

- Forgetting `notifyListeners()` means the UI will not update.
- Calling `setState` and `notifyListeners` together for the same data is usually unnecessary.
- Recreating the model during `build` can create a new listenable and lose subscriptions.
- Not disposing a separately created `ChangeNotifier` can leak resources in larger apps.

## Practice ideas

1. Add a decrement method.
2. Add a reset method.
3. Display a second text value derived from `_count`.
4. Add a second `Incrementer` for a value passed by the model.
