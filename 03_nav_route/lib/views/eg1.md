# `eg1.dart` Companion Note

## Beginner story
This is the simplest navigation demonstration. It has two pages, but the source currently leaves the navigation methods as placeholders. The goal is to understand the navigation stack: pushing adds a route on top, and popping removes the top route.

## Navigation flow
```text
Page1 (bottom)
  push Page2 -> Page2 on top
  pop -> back to Page1
```

`Page2` already has an AppBar back button, because `Scaffold`-based routes can provide automatic stack navigation.

## Key widgets/classes
- `App1`: configures `MaterialApp` and chooses `Page1` as `home`.
- `Scaffold`: provides the basic page structure and AppBar.
- `AppBar`: displays a title and normally supplies a back button on pushed routes.
- `TextButton`: triggers navigation.
- `Navigator.push(...)`: adds a route.
- `Navigator.pop(...)`: removes the current route.

## Common mistakes
- Writing `Navigator.pop` before the page was pushed can remove the wrong route.
- Creating a second `MaterialApp` inside an existing app is usually unnecessary.
- Passing data through a constructor is easiest for forward navigation, but route design is important for large apps.
- Do not rely on the AppBar back button when you also need custom cleanup or a return value.

## Practice ideas
1. In `Page1`, push `Page2` using `MaterialPageRoute`.
2. In `Page2`, use `Navigator.pop(context)`.
3. Add a page title and navigation counter to both routes.
