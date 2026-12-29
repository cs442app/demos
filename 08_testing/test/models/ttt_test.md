# ttt_test.dart Companion Note

## Purpose
This file tests the Tic-Tac-Toe model without Flutter widgets.

## Flow
Tests cover initial state, move alternation, reset behavior, X wins, O wins, and draws.

## Key APIs
- `test()`: runs one unit test.
- `group()`: groups model behavior.
- `expect()`: verifies state and results.

## Expected behavior
The suite should confirm X starts, moves alternate, reset clears the board, and each end condition is detected.

## Common beginner mistakes
- Testing UI code where only model logic is needed.
- Using a winning move sequence that accidentally belongs to the other player.
- Not checking all cells after reset.

## Practice ideas
- Parameterize the winning rows, columns, and diagonals.
- Test that play is ignored after a win.
- Test reset after a draw.
