# `eg1.dart` Companion Note

## Purpose

This file introduces an **uncompleted stateful-counter exercise**. `App1` shows `IncrementableCounter`, but `IncrementableCounter` is currently a `StatelessWidget`, so its counter cannot change.

## Widget and state story

The widget tree is:

- `App1`
- `IncrementableCounter`
- `Column`
- `Text`
- `ElevatedButton`

`IncrementableCounter` receives an `increment` value but stores `_counter` as a final field initialized to `0`. The `_counter` field is private and cannot vary through the current widget implementation.

The comments ask how to convert this widget into a stateful widget. Pressing the button currently only prints a message.

## Execution flow

1. `App1.build` creates `IncrementableCounter(increment: 1)`.
2. `_counter` starts at `0`.
3. The text displays `Counter: 0`.
4. The button is pressed.
5. `onPressed` executes `print(...)`.
6. The UI does not rebuild or increment.

## Important classes and parameters

- `App1`: stateless wrapper that passes an increment amount.
- `IncrementableCounter`: the widget intended to own the counter.
- `increment`: required `int` value passed into the counter.
- `_counter`: private counter field.
- `mainAxisAlignment.center`: centers the column's children.
- `ElevatedButton.onPressed`: callback that runs on press.

## Key terms

- **State:** information that can change and should update the UI.
- **StatefulWidget:** creates a separate `State` object for its mutable data.
- **setState:** tells Flutter to rebuild after changing state.
- **Private field:** a Dart name beginning with `_` is private to its library.
- **Widget property:** a stateful widget's configuration is available from the `State` object through `widget`.

## Common mistakes

- Adding `setState` to a `StatelessWidget` is not possible.
- Changing `_counter` without `setState` will not rebuild the UI.
- A `final` counter can be fixed for the life of the widget and cannot be reassigned.
- The print callback is not a state update.
- Do not forget to make the increment value configurable inside the converted state.

## Practice ideas

1. Convert `IncrementableCounter` to `StatefulWidget` with `_IncrementableCounterState`.
2. Move `_counter` into the state class.
3. In the callback, use `setState(() { _counter += widget.increment; })`.
4. Try increment values of 1, 2, and 5.
