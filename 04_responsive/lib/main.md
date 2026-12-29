# `main.dart` Companion Note

## Beginner story
This file starts the responsive demo and directly selects `App1`. In the source, imports bring in five examples, while `main()` calls `runApp(const App1())`.

## App flow
```text
main() -> runApp(App1) -> Flexible and Expanded example
```

The app imports `App2` through `App5`, but those widgets are not used until `main()` or another parent chooses them.

## Key classes
- `main()`: app entry point.
- `runApp(...)`: starts the widget tree.
- `App1` through `App5`: separate responsive-layout demonstrations.
- `StatelessWidget` and `StatefulWidget`: used throughout the five demo widgets.

## Common mistakes
- Importing `eg2.dart` does not switch to `App2`; `runApp` must receive `App2`.
- The demo does not run from a README entry; the source in `main.dart` controls startup.
- Avoid accidentally instantiating two app roots by nesting `App1` inside another demo.

## Practice ideas
1. Change the startup class to `App2`, `App3`, `App4`, or `App5`.
2. Add a launcher widget with five buttons that switches demos using local state.
3. Resize the window while changing demos and record how each layout behaves.
