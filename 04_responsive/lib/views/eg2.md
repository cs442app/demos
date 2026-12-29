# `eg2.dart` Companion Note

## Beginner story
This is a deliberately non-responsive desktop-style layout. It always keeps a menu taking 1/4 of the width and content taking 3/4 of the width.

## Layout flow
```text
Row
  Expanded(flex: 1) -> Menu
  Expanded(flex: 3) -> selected page content
```

The `_selectedIndex` State variable controls which menu item is shown. `setState` rebuilds the text area after a menu tap.

## Key widgets/classes
- `App2`: owns the menu index as state.
- `_menuItems`: data containing the available pages.
- `_selectPage`: changes state.
- `Row`: places menu and content side by side.
- `Expanded(flex: 1)` and `Expanded(flex: 3)`: create a 1:3 width ratio.
- `Menu`: builds a reusable `ListView` of `ListTile` widgets.

## Common mistakes
- On a narrow phone, a 1/4 menu leaves very little room for content.
- The layout is visually responsive to width proportions but is not adaptive to device size.
- `items.indexOf(item)` may be ambiguous if duplicate strings appear.
- State must call `setState`; changing `_selectedIndex` directly will not rebuild.

## Practice ideas
1. Run the app at narrow and wide widths and compare overflow or usability.
2. Replace duplicate lookup with `mapIndexed` or pass the actual index.
3. Convert this fixed menu to a drawer for narrow screens.
