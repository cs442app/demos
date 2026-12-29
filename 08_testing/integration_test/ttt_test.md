# ttt_test.dart Companion Note

## Purpose
This integration/widget test exercises the complete Tic-Tac-Toe app rather than only the model or board.

## Flow
Each test pumps `TTTApp`, taps real cell keys, waits for frames, and checks icons or dialogs. It includes valid moves, repeat moves, X win, O win, and tie.

## Key APIs
- `pumpWidget(const TTTApp())`: builds the full app.
- `tester.tap` and `ValueKey`: perform real UI interaction.
- `pumpAndSettle`: wait for setState, snackbars, and dialogs.
- `find.text` and `find.byIcon`: verify user-visible outcomes.

## Expected behavior
Simple moves show two X and two O icons. An occupied cell warns; wins show the correct winner; a full draw shows “Tie.”

## Common beginner mistakes
- Using an incorrect move sequence for the intended winner.
- Tapping before the previous frame or dialog is settled.
- Reusing one app instance between tests instead of pumping a fresh one.

## Practice ideas
- Add reset-button coverage.
- Test a win on each direction.
- Add assertions for the game-over move before checking the dialog.
