# `eg5.dart` Companion Note

## Beginner story
This app implements a master-detail pattern that changes shape by screen width. Narrow screens use the navigation stack; wide screens show list and detail side by side.

## Layout flow
```text
LayoutBuilder reads maxWidth
  width < 800 -> SingleLayout
    tap item -> push detail route
  width >= 800 -> DoubleLayout
    list Expanded 1/4 + detail Expanded 3/4
```

The collection is supplied once above the layout. Both layouts can read and notify the same `MacGuffinCollection`.

## Key widgets/classes
- `LayoutBuilder`: rebuilds from available constraints.
- `SingleLayout`: list-only page that pushes a detail route.
- `DoubleLayout`: side-by-side `Row` layout.
- `MacGuffinsListPage`: reusable list for both layouts.
- `MacGuffinDetailPage`: reads `selectedIndex` and displays the item or empty-state text.
- `ChangeNotifierProvider.value`: shares one existing collection with a pushed route.
- `Consumer`: rebuilds list highlighting or detail content.
- `NumberFormat.currency`: formats the price.

## Common mistakes
- At wide size, no separate push is needed; selecting an item changes shared state.
- On narrow size, after pop the code clears `selectedIndex`, preventing stale selection.
- A detail Consumer should handle `selectedIndex == null` before indexing.
- `LayoutBuilder` uses constraints, not always the same value as `MediaQuery.sizeOf`.
- A width of exactly 800 uses `DoubleLayout` because the check is `< 800`.

## Practice ideas
1. Move the breakpoint to 700 or 900 and test both layouts.
2. Clear a selected item before entering wide layout as the window rotates.
3. Add edit controls to the wide detail view while keeping the narrow route behavior.
