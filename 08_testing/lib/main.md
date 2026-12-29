# main.dart Companion Note

## Purpose
This file starts the testing demo. The active app is `FavoritesApp`; the Tic-Tac-Toe app is present but commented out.

## Flow
`main()` calls `runApp()` once. That function gives the chosen top-level widget to Flutter and creates the app's widget tree.

## Key APIs
- `runApp`: starts a Flutter application.
- `FavoritesApp`: the active favorites demo.
- `TTTApp`: the Tic-Tac-Toe demo, left for manual switching.

## Expected behavior
Running this project normally opens the Favorites demo. Changing the comment placement can instead open Tic-Tac-Toe.

## Common beginner mistakes
- Uncommenting `runApp(const TTTApp())` without commenting out the Favorites call can start two apps.
- Assuming an unused import causes a problem; the file's ignore comment hides those demo imports.

## Practice ideas
- Switch the app being launched.
- Add a simple route selector and remove the unused imports.
