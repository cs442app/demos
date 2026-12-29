# layout.dart Companion Note

## Purpose
This file contrasts expensive intrinsic layout with an efficient `ListTile` layout.

## Flow
The Broken app wraps 500 list items in `IntrinsicHeight` and `IntrinsicWidth`, forcing extra layout passes. The Fixed app uses a `ListTile` and its built-in layout.

## Key APIs
- `ListView.builder`: lazily builds list entries.
- `IntrinsicHeight` and `IntrinsicWidth`: ask children to calculate intrinsic sizes.
- `ListTile`: efficiently combines leading, title, and subtitle.

## Expected behavior
The Broken app can spend more layout time; the Fixed app should stay closer to the 16 ms frame budget.

## Common beginner mistakes
- Using intrinsic widgets for every item in a scrolling list.
- Measuring layout with a short or low-activity trace.
- Thinking `ListTile` is only for settings screens.

## Practice ideas
- Replace `ListTile` with a custom `Row` and compare.
- Add fixed heights for items and test the result.
- Profile 500 items with and without each intrinsic wrapper.
