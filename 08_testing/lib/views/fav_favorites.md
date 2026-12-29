# fav_favorites.dart Companion Note

## Purpose
This file displays the numbers currently stored in the favorites model and lets the user remove them.

## Flow
`FavoritesPage` uses `Consumer<Favorites>` to rebuild its list whenever favorites change. `FavoriteItemTile` removes a number and shows a snackbar.

## Key APIs
- `Consumer<Favorites>`: rebuilds only the part wrapped by its builder.
- `ListView.builder`: builds the current favorites list.
- `Provider.of(..., listen: false)`: performs an action without making this tile subscribe again.
- `SnackBar`: confirms removal.

## Expected behavior
The list contains exactly the model's favorite items. Tapping a close button removes the item and immediately shortens the list.

## Common beginner mistakes
- Iterating over `_favoriteItems` instead of the public `items` getter.
- Forgetting to use `listen: false` for an action-only lookup.
- Expecting the source list and the displayed list to be separate.

## Practice ideas
- Add a “clear all” button.
- Sort favorites before displaying them.
- Show a message when the list becomes empty.
