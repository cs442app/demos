# `main.dart` Companion Note

## Purpose

This file is the entry point for the state-management demonstrations. It installs a `MaterialApp`, adds a title, and displays `App1` in a centered `Scaffold`.

The file imports several `App` examples, `App1` through `App6`, but only `App1` is currently selected as the home widget.

## Widget and state story

The widget tree is:

- `MaterialApp`
- `Scaffold`
- `AppBar`
- `Center`
- `App1`

`App1` is currently the only demo mounted by `main()`. Because it is a stateless wrapper, it builds and returns `IncrementableCounter`.

## Execution flow

1. `main()` calls `runApp`.
2. `MaterialApp` creates the app and theme behavior.
3. `Scaffold` creates the common page structure.
4. `AppBar` displays “State Management Demo.”
5. `Center` gives the body a centered layout area.
6. `App1.build` returns `IncrementableCounter(increment: 1)`.
7. The selected example builds its widgets.

## Important parameters

- `title: 'Flutter State'`: sets the app title used by the platform.
- `home`: the first screen/root widget.
- `body`: the main content below the app bar.
- `const Center(child: App1())`: reuses a compile-time constant wrapper and its child.

## Key terms

- **Entry point:** `main()` is where Dart starts the program.
- **Root widget:** the widget passed to `runApp`.
- **State management:** the process of storing and sharing data that can change while the app runs.
- **Stateless widget:** a widget that does not own changing state.

## Common mistakes

- Importing `App2` through `App6` is not enough to show them; `body` must select them.
- To preview a different example, change `App1` to `App2`, `App3`, and so on.
- Keep exactly one active `runApp` call.
- Do not confuse the app title with the `AppBar` title; they are separate values.

## Practice ideas

1. Change the body from `App1` to each example and run the app.
2. Change the app title and app bar title.
3. Replace `Center` with `Padding` or `Align`.
4. Remove the app bar and observe how the layout changes.
