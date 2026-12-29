# `eg3a.dart` Companion Note

## Beginner story
This demo teaches the standard list-to-detail pattern. A list screen creates 50 `MacGuffin` models. Tapping a row pushes an edit screen and passes that item.

## Navigation flow
```text
MacGuffinsListPage
  tap index
  copy MacGuffin for editing
  push MacGuffinEditPage
  save pops
```

In this version, the edit screen updates a copy, but `Navigator.pop` does not return it. Therefore the list does not receive a changed copy.

## Key widgets/classes
- `StatefulWidget` and `initState`: create a stable list in the State object.
- `ListView.builder`: efficiently builds visible list rows.
- `ListTile`: combines title, tap action, and optional subtitle.
- `TextFormField`: shows an editable text field.
- `onChanged`: updates a model field as the user types.
- `MacGuffin.from`: creates an isolated edit copy.

## Common mistakes
- Passing the original model directly can accidentally change list data while editing.
- `TextFormField.initialValue` is not an ongoing connection to a controller.
- Saving requires a return value or shared state; merely editing a copy is not enough.
- `setState` is needed only when the State widget itself owns the data to rebuild.

## Practice ideas
1. Make Save return the edited copy to the list.
2. Add a separate Cancel button that pops with no result.
3. Add validation so a blank name is not allowed.
