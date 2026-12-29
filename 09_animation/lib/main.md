# main.dart Companion Note

## Purpose
This file defines the five-tab animation demo application and switches between demos by index.

## Flow
`main()` calls `runApp(const App())`. `_AppState` stores `_selectedIndex`. The bottom icon buttons call `setState()` and the switch chooses a demo widget.

## Key APIs
- `StatefulWidget`/`State`: stores the selected tab index.
- `BottomAppBar` and `IconButton`: create five navigation buttons.
- `setState`: rebuilds after a selection change.
- Dart `switch`: returns the widget for the current index.

## Expected behavior
Tapping the first five icons replaces the centered demo while keeping the app frame and bottom bar.

## Common beginner mistakes
- Not calling `setState()` after changing `_selectedIndex`.
- Using an index outside 0–4 and relying on the fallback.
- Importing every demo but forgetting to show each one in the switch.

## Practice ideas
- Replace bottom icons with labels.
- Add page titles for each selected demo.
- Animate the transition between demo widgets.
