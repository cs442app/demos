# fav_favorites_test.dart Companion Note

## Purpose
This widget test verifies the favorites-only page and removal button.

## Flow
`createFavoritesScreen()` creates a provider and stores its model in a global test variable. `addItems()` adds even-numbered favorites. Tests inspect the list and remove the first item.

## Key APIs
- `ChangeNotifierProvider`: supplies test state.
- `pumpAndSettle`: rebuild after model changes.
- `widgetList`: counts matching close icons.
- `lessThan`: matcher for a reduced item count.

## Expected behavior
After adding even numbers 0 through 8, a ListView appears and removing one reduces the close-icon count.

## Common beginner mistakes
- Calling `addItems()` before `pumpWidget()` so `favoritesList` is not initialized.
- Sharing state between test cases through the global variable.
- Using a finder after rebuilding without pumping first.

## Practice ideas
- Replace the global with a provider variable returned by a test helper.
- Add a test for removing every item.
- Verify the empty state after the last removal.
