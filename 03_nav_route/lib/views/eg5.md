# `eg5.dart` Companion Note

## Beginner story
This demo combines multiple navigation styles: a drawer changes the selected main area, and tabs switch content inside the Home area. It also connects all views to one shared Provider collection.

## Navigation flow
```text
AlltheThings selectedIndex = 0
  drawer item 0 -> tabbed Home
  drawer item 1 -> MacGuffins list
  drawer item 2 -> Settings
  TabBar + TabBarView -> one of three tab bodies
```

Drawer selection is application-state navigation inside the existing Scaffold. It is not a route stack: `Navigator.pop` only closes the drawer.

## Key widgets/classes
- `AlltheThings`: tracks `_selectedIndex` and swaps the body.
- `MyDrawer`: receives selection and a callback function.
- `Drawer`: slide-out navigation panel.
- `ListTile.selected`: visually marks the active drawer item.
- `DefaultTabController`: connects `TabBar` and `TabBarView`.
- `TabBar` / `TabBarView`: display a coordinated row of tabs and matching bodies.
- `MacGuffinCollection`: remains available to nested pages and tabs through Provider.

## Common mistakes
- A drawer item index must match the `switch` cases exactly.
- `Navigator.pop(context)` closes the drawer, while `_changeSelection` controls the page body.
- `_tabs.length` must match the number of `TabBarView` children.
- A nested `Scaffold` can create more than one AppBar; understand where each AppBar is placed.

## Practice ideas
1. Add a fourth drawer item and a matching body widget.
2. Give each tab more meaningful content.
3. Replace the `switch` with a map of indices to widgets.
