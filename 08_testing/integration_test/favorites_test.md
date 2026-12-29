# favorites_test.dart Companion Note

## Purpose
This integration/widget test covers the complete Favorites flow and long-list scrolling.

## Flow
The app is pumped, the first three item hearts are tapped, favorites are opened, and each favorites item is removed. A separate test drags until Item 99 becomes visible.

## Key APIs
- `pumpWidget`: starts the app.
- `tester.tap`: interacts with buttons.
- `pumpAndSettle`: waits for navigation and snackbar work.
- `dragUntilVisible`: scroll to a hidden item.

## Expected behavior
Three items can be added and removed through the UI. A long list scroll reaches Item 99.

## Common beginner mistakes
- Assuming navigation begins without a pump.
- Removing more items than were added.
- Using coordinates instead of keys or finders for scrolling.

## Practice ideas
- Verify that Item 99 can become a favorite.
- Navigate back and confirm remaining favorites show filled hearts.
- Test repeated open/close navigation.
