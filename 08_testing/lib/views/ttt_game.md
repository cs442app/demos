# ttt_game.dart Companion Note

## Purpose
This file is the Tic-Tac-Toe app shell and connects taps on the board to game rules.

## Flow
`TTTApp` creates `GameScreen`. `_GameScreenState` owns a `TTTModel` and passes it plus `_processTap` to `TTTBoard`. The refresh button calls `reset()`.

## Key APIs
- `StatefulWidget` and `setState`: rebuild after model changes.
- `ScaffoldMessenger` and `SnackBar`: report invalid taps.
- `AlertDialog`: announce wins or ties.
- `_processTap`: validates and applies one move.

## Expected behavior
Valid moves alternate X and O. Repeat moves show a snackbar; game completion shows an X win, O win, or tie dialog.

## Common beginner mistakes
- Calling `setState` around the wrong object or outside the model update.
- Showing the win dialog before the move has been recorded.
- Resetting the model and also opening stale dialogs.

## Practice ideas
- Add a turn label to the app bar.
- Prevent the dialog from opening more than once.
- Add score tracking across reset games.
