# `main.dart` Companion Note

## Purpose

This file is a small tour of basic Flutter widgets. It shows several ways to build a screen, starting with a plain `Text` or `Placeholder` and ending with Material and Cupertino layouts, lists, and custom widgets.

## Widget and code story

`main()` is the app's entry point. It calls `runApp(...)` with the widget tree that Flutter should display.

The file contains 11 numbered examples. Each example calls `runApp` with a complete widget tree. In a real app, only one root app is usually kept in `main()`. In this teaching file, later calls replace earlier demonstrations, so the final example (`MyApp`) is the example to see without editing or commenting out earlier calls.

Important widgets include:

- `Placeholder`: an empty box that marks where future content may go.
- `Text`: displays text.
- `Center`: puts its child in the center of its available space.
- `Column` and `Row`: arrange children vertically or horizontally.
- `MainAxisAlignment.spaceAround`: spreads children along the main axis with space around them.
- `Directionality`: provides inherited text direction, usually `TextDirection.ltr` (left to right).
- `MaterialApp` and `Scaffold`: provide a Material app and a common page structure.
- `AppBar`: the bar at the top of a page.
- `FloatingActionButton`: the circular action button.
- `BottomAppBar` and `Drawer`: bottom navigation/side drawer examples.
- `ListView`: a scrollable list.
- `ListTile`: one convenient row for a list.
- `CupertinoApp` and `CupertinoPageScaffold`: iOS-style app and page widgets.
- `TextButton` and `CupertinoButton`: tappable buttons.

The custom widgets `MyList` and `MyTile` demonstrate composition. `MyList` uses `List.generate` to make 100 `MyTile` objects. Each `MyTile` receives a required `int index` and displays `"Item $index"`.

## Execution flow

1. Flutter starts `main()`.
2. The first `runApp` call attaches the first root widget.
3. Each later `runApp` call attaches another demonstration. In normal execution, the last active demonstration is the `MyApp` app from `views/eg.dart`.
4. `MyApp` is itself a `StatelessWidget`, so Flutter calls its `build` method to create the screen.
5. `MyList` and `MyTile` are also stateless, which means their displayed values come from constructor fields rather than changing state.

## StatelessWidget terms

`StatelessWidget` is a widget whose configuration does not change internally. It has a `build(BuildContext context)` method that creates its UI. `BuildContext` gives a widget information about its location in the widget tree.

The `const` keyword marks a value as compile-time constant. `super.key` passes the optional widget key to the parent `StatelessWidget` class.

## Common mistakes

- Do not leave several `runApp` calls in a real app unless you intentionally understand the replacement behavior.
- Add `Directionality` or use `MaterialApp`/`CupertinoApp` before using widgets that need inherited direction or theme information.
- Put layouts in a scrollable parent when their content may be larger than the screen.
- Remember to make a list's child count and scroll behavior deliberate. `ListView(children: ...)` can be used for a fixed set; `ListView.builder` is useful for large or growing lists.
- Use `const` only for values that are truly constant.

## Practice ideas

1. Comment out examples except one and compare the visible screen.
2. Change `MainAxisAlignment` or `mainAxisAlignment` values.
3. Replace the 100 generated list items with a shorter or longer list.
4. Add a subtitle or leading icon to `ListTile`.
5. Convert one example into a custom widget.
