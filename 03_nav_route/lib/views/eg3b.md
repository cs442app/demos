# `eg3b.dart` Companion Note

## Beginner story
This version completes the list-and-detail flow with `async`/`await`. The list waits for the edit route to return the updated model, then safely updates its own data.

## Navigation flow
```text
tap row
  push edit route
  await result
  route pops with edited MacGuffin
  check mounted
  if changed, setState
```

The copy constructor protects the original while editing. Save returns the copy; Cancel or the AppBar back button returns `null`.

## Key widgets/classes
- `_editMacGuffin` `async`: suspends at `await` and resumes later.
- `Navigator.push<MacGuffin?>`: awaits an optional returned model.
- `mounted`: protects State after the async gap.
- `result != null && result != data[index]`: commits only meaningful changed data.
- `setState`: rebuilds the list after replacing the item.
- `Operator ==`: enables the model comparison.

## Common mistakes
- Awaiting a navigation future from a StatelessWidget is awkward because there is no State lifecycle check.
- In a State method, check `mounted`, not `context.mounted`.
- A null result must not be written into the list.
- Changing fields mutably means equality can compare their current values; a copy is still important for cancel behavior.

## Practice ideas
1. Show an updated subtitle after Save.
2. Add a button that cancels with `Navigator.pop(context, null)`.
3. Add a count of unsaved changes or a confirmation dialog.
