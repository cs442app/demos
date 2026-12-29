# `eg2b.dart` Companion Note

## Beginner story
This demo sends data forward and receives an answer back. `Navigator.push` returns a `Future`, which completes after the detail route is popped. The `.then` callback handles the eventual result.

## Navigation flow
```text
QuestionPage chooses a question
  push DecisionPage -> future waiting
  DecisionPage pops with a String answer
  future completes
  callback checks context.mounted
  show SnackBar
```

The delay between pushing and popping is called an async gap. `context.mounted` prevents using a widget context after its page may have been disposed.

## Key widgets/classes
- `Future<String?>`: a delayed result that may contain a string or null.
- `Navigator.push<String?>`: specifies the route's return type.
- `MaterialPageRoute<String>`: identifies the result type supplied by pop.
- `.then(...)`: runs code when the future completes.
- `context.mounted`: checks whether the widget still belongs to the mounted widget tree.
- `ScaffoldMessenger` and `SnackBar`: show the selected answer.

## Common mistakes
- Forgetting the generic types can make null and result handling unclear.
- Using `Navigator.pop(context)` with no value produces `null`.
- Using `context` after an async gap without a mounted check can cause an invalid-context error.
- The AppBar back button pops with `null`, so the callback should handle that.

## Practice ideas
1. Change the SnackBar text for `null` results.
2. Add an explicit “Cancel” button that calls `Navigator.pop(context, null)`.
3. Rewrite `.then` with `async`/`await` and keep the mounted check.
