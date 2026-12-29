# ttt_board_test.dart Companion Note

## Purpose
This widget test file verifies the Tic-Tac-Toe board and demonstrates Mockito mocks.

## Flow
`createBoard()` wraps `TTTBoard` in a minimal Flutter app. Tests inspect the GridView, tap nine keys, use real model objects, and use `MockTTTModel` values.

## Key APIs
- `testWidgets` and `WidgetTester`: build and interact with widgets.
- `find.byType`, `find.byKey`, `find.byIcon`: locate widgets.
- `pumpWidget`: place a test widget tree on screen.
- `mockito` `@GenerateMocks`, `when`, and `any`: simulate model data.

## Expected behavior
The board shows nine InkWell targets. Real and mocked player values produce the expected X/O icons.

## Common beginner mistakes
- Forgetting to run mock generation after annotations change.
- Testing only the mock and never the real model.
- Pumping a widget and then assuming a frame is complete when no pump is needed.

## Practice ideas
- Add a test that a callback receives the selected row and column.
- Verify the occupied cells do not appear playable.
- Remove Mockito and repeat the board tests with real model states.
