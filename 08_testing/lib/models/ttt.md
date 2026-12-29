# ttt.dart Companion Note

## Purpose
`TTTModel` contains all Tic-Tac-Toe state and rules without depending on widgets.

## Flow
The 3×3 board starts empty and X starts. `playAt()` places the current player, switches turns, and notifies listeners. `winner()` and `isGameDone` check for a win or a full board.

## Key APIs
- `Player`: enum for X and O.
- `ChangeNotifier`: model change notifications.
- `[]`: custom lookup syntax such as `model[(row, col)]`.
- `playAt`, `playable`, `reset`, `winner`, `isGameDone`: gameplay operations and checks.

## Expected behavior
Only empty cells can be played while the game is not over. A row, column, or diagonal win ends the game; a full board with no winner is a draw.

## Common beginner mistakes
- Forgetting to switch player after a move.
- Allowing a move after `isGameDone`.
- Mixing row/column indexes or treating the board as a flat list.
- Calling `notifyListeners()` in a state change that should not occur.

## Practice ideas
- Add tests for every winning row and column.
- Add a move counter.
- Change the model to support a 4×4 board.
