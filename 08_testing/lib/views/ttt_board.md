# ttt_board.dart Companion Note

## Purpose
`TTTBoard` draws the visible 3×3 grid and forwards cell taps to a callback.

## Flow
`LayoutBuilder` gets available space. `GridView.builder` creates nine cells. Each `InkWell` finds its row and column, displays the model value, and calls `onTap`.

## Key APIs
- `LayoutBuilder`: provides current width and height constraints.
- `GridView.builder`: creates nine grid cells lazily.
- `InkWell`: adds tap feedback and an `onTap` callback.
- `ValueKey('cell-row-col')`: uniquely identifies each cell in tests.

## Expected behavior
Empty cells show no icon. X is `Icons.close`; O is `Icons.circle_outlined`. Tapping sends the row and column to the parent.

## Common beginner mistakes
- Confusing index with row or column.
- Forgetting that `onTap` is optional.
- Hard-coding a child aspect ratio or assuming an exact screen size.

## Practice ideas
- Add keyboard or accessibility labels.
- Replace icons with custom-painted symbols.
- Change the board to 4×4 using a shared board-size setting.
