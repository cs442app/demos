# fav_home.dart Companion Note

## Purpose
This file builds the main favorites screen and a list of 100 selectable items.

## Flow
`FavoritesApp` provides one `Favorites` model above `MaterialApp`. `HomePage` shows a list. Each `ItemTile` reads the model and updates it when its heart button is tapped.

## Key APIs
- `ChangeNotifierProvider`: provides shared favorites state.
- `Provider.of<Favorites>(context)`: reads state from the widget tree.
- `ListView.builder`: lazily builds visible list items.
- `Navigator.push` and `MaterialPageRoute`: open the Favorites page.
- Value keys such as `text_0`, `icon_0`, and `Favorites`: make widgets easy to test.

## Expected behavior
Tapping a heart toggles it and shows an added or removed snackbar. The app-bar heart navigates to the favorites list.

## Common beginner mistakes
- Building the 100-item list eagerly instead of using `builder`.
- Forgetting `notifyListeners()` in the model.
- Using a provider above the route in the wrong place.
- Updating provider state without rebuilding the tile or expecting all tiles to refresh.

## Practice ideas
- Add empty-list guidance.
- Add item removal directly from the main list.
- Test that two separately added items remain favorites after navigation.
