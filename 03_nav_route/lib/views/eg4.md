# `eg4.dart` Companion Note

## Beginner story
This demo moves repeated list data out of individual page State and into a shared `MacGuffinCollection`. The Provider package makes the collection available to pages while keeping the route stack separate.

## Navigation flow
```text
App4 creates Collection
  ChangeNotifierProvider owns it
  list Consumer rebuilds on notification
  tap a row
  new route receives the same collection via .value
  edit copy
  collection.update()
  notifyListeners()
  pop
```

## Key widgets/classes
- `MacGuffinCollection with ChangeNotifier`: owns data and announces changes.
- `notifyListeners()`: tells listening widgets to rebuild.
- `ChangeNotifierProvider.create`: creates the collection once.
- `ChangeNotifierProvider.value`: exposes an existing collection to a new route.
- `Consumer`: rebuilds only the list UI when collection data changes.
- `Provider.of(..., listen: false)`: reads data in `initState` without rebuilding for updates.
- `_editedMacGuffin`: temporary copy for cancel/commit behavior.

## Common mistakes
- Using `.create` instead of `.value` for a route would create or share the wrong instance.
- Adding `listen: true` in `initState` is not the normal pattern; it is too early for lifecycle work.
- Forgetting `notifyListeners()` leaves Consumers with stale UI.
- Mutating `_collection[index]` is not available safely because the collection only exposes read access; use `update`.

## Practice ideas
1. Add a Delete method that updates the collection and rebuilds the list.
2. Replace `Consumer` with `context.watch` and `context.read` style usage.
3. Change `MacGuffinCollection` to add a count getter.
