# fav_home_test.dart Companion Note

## Purpose
This file tests the Favorites home page and scroll behavior.

## Flow
`createHomeScreen()` provides a fresh `Favorites` model. Tests verify the list, scrolling, heart toggling, and snackbar text.

## Key APIs
- `pumpWidget`: starts the widget tree.
- `fling` and `pumpAndSettle`: simulate scrolling and wait for animation.
- `find.byIcon`, `find.text`, `find.byType`: locate widgets and text.
- `pumpAndSettle(duration)`: wait while handling snackbars and animations.

## Expected behavior
The list appears, Item 0 disappears after a fling, hearts toggle, and the snackbar reports each action.

## Common beginner mistakes
- Reusing stale widget finders after the list rebuilds.
- Calling `pumpAndSettle` with an infinite animation.
- Assuming `.first` always points to the item you intended.

## Practice ideas
- Test that scrolling does not reset favorites.
- Verify that tapping Item 99 works.
- Split the tests into add and remove cases.
