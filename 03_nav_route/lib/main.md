# `main.dart` Companion Note

## Beginner story
This file is the app's front door. `main()` starts Flutter, and `runApp` places `MainApp` into the app window. At present, `MainApp` simply returns `App1`, so this project demo begins with the first navigation example.

## App flow
```text
main() -> runApp(MainApp) -> App1 -> Page1
```

Imports make the other demos available, but only `App1` is started. To try another demo, change `App1` to `App2`, `App3`, `App4`, or `App5`; each name refers to a demo class in a separate view file.

## Key classes
- `main()`: required Dart entry point for a Flutter app.
- `runApp(...)`: inserts the widget tree into the screen.
- `MainApp`: currently chooses which demo is shown.
- `App1` and the other imported app classes: create a `MaterialApp` and define a starting page.

## Common mistakes
- Do not forget the matching import for a demo class.
- Use the class name exactly: Dart names are case-sensitive.
- A new app class does not run unless `runApp` or `MainApp` reaches it.
- Changing the imports is not enough; `runApp(const MainApp())` still depends on `MainApp.build()` choosing that widget.

## Practice ideas
1. Switch the demo from `App1` to `App2`, then to `App3`, and observe the changes.
2. Add a short comment explaining which demo is currently selected.
3. Replace the demo picker with a simple screen that lets the user choose among app examples.
