# `eg4.dart` Companion Note

## Beginner story
This is a basic responsive layout. Below 600 logical pixels it uses an AppBar and drawer; above 600 it uses a permanent side menu. The content area fills the remaining width.

## Layout flow
```text
width < 600
  AppBar + Drawer + content
width > 600
  permanent Menu + content
width == 600
  neither drawer nor menu (boundary edge)
```

The comment asks what should happen at exactly 600. The conditions are currently not symmetrical: both use strict `<` or `>` rather than `<=`.

## Key widgets/classes
- `MediaQuery.sizeOf(context)`: reads current width and height.
- `_selectedIndex`: stores the chosen menu item.
- `appBar`: null or an AppBar based on width.
- `drawer`: null or a Drawer based on width.
- `Expanded(flex: 1)`: permanent menu for large screens.
- `Expanded(flex: 3)`: content area.
- `Menu.isDrawer`: lets the widget close the drawer after selection.

## Common mistakes
- Strict `< 600` and `> 600` leave a 600-pixel gap with no menu/drawer.
- `Navigator.pop(context)` closes the drawer but is not needed for the permanent menu.
- `Container()` is an empty menu placeholder on narrow screens.
- Screen pixels should not be confused with logical pixels returned by `MediaQuery`.

## Practice ideas
1. Make the breakpoint rules consistent using `width < 600` and `width >= 600`.
2. Show the selected menu name in content rather than only the dimensions.
3. Extract 600 into a named constant or configuration class.
