# favorites.dart Companion Note

## Purpose
`Favorites` is the shared data model for item numbers the user has marked as favorites.

## Flow
`add()` and `remove()` change the private list. Each method then calls `notifyListeners()`, telling `ChangeNotifier` consumers that the UI should refresh.

## Key APIs
- `ChangeNotifier`: a small state-management base class.
- `_favoriteItems`: private list of favorite item numbers.
- `items`: read-only access to the list through a getter.
- `notifyListeners()`: announces state changes.

## Expected behavior
Adding an item adds its number; removing it deletes that number. No duplicate handling or persistence is included.

## Common beginner mistakes
- Mutating `items` directly and forgetting to notify listeners.
- Returning the private list while confusing it with a copy.
- Using `remove()` for a value that is not present; `List.remove` simply fails to find it.

## Practice ideas
- Prevent duplicate favorites.
- Return an added or removed Boolean.
- Persist favorites with `shared_preferences`.
