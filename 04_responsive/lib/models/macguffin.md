# `lib/models/macguffin.dart` Companion Note

## Beginner story
This model supplies realistic sample data to the final responsive drill-down demo. It also stores the currently selected index for a collection, allowing list and detail widgets to share selection state.

## Data flow
`MacGuffinCollection` creates random names, descriptions, and prices. `ChangeNotifier` tells Consumer widgets to rebuild when selection or item data changes.

## Key classes and features
- `MacGuffin`: stores `name`, `description`, and `price`.
- `MacGuffinCollection`: owns a private list of models.
- `WordGenerator`: generates names and sentences.
- `Random`: generates an item price.
- `selectedIndex`: nullable, because no item may be selected.
- `notifyListeners()`: rebuilds dependent widgets after setter or update calls.
- `operator []`: provides read access to a model by index.
- `update(...)`: replaces an item and notifies listeners.

## Common mistakes
- `MacGuffin.from` currently does not copy `price`, even though price is part of the model. That matters if another demo edits a copy.
- `==` compares only name and description, not price.
- `hashCode` should correspond to every field compared in `==`.
- Random values change whenever a collection is recreated.

## Practice ideas
1. Update `MacGuffin.from` to copy `price`.
2. Include `price` in `==` and `hashCode`.
3. Add a method that sorts or filters the collection.
