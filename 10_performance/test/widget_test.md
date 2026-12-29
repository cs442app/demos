# widget_test.dart Companion Note

## Purpose
This is Flutter's generated counter smoke test, but it currently imports `performance/main.dart`, which does not define `MyApp`.

## Flow
The test pumps `MyApp`, verifies 0, taps an add icon, pumps one frame, and verifies 1.

## Key APIs
- `testWidgets`: defines an asynchronous widget test.
- `WidgetTester.pumpWidget` and `pump`: build a widget and advance frames.
- `find.text` and `find.byIcon`: locate widgets.
- `findsOneWidget` and `findsNothing`: verify matches.

## Expected behavior
As written, this test will not compile against the current performance demo unless `MyApp` or a compatible counter app exists.

## Common beginner mistakes
- Leaving a template test after replacing the generated app.
- Expecting `pump()` to run every animation or waiting too long.
- Assuming a tap triggers a frame without `pump()`.

## Practice ideas
- Replace it with tests for one of the actual Broken or Fixed apps.
- Add a test that the Memory Leak Fixed app stops adding items after disposal.
- Test a CPU button in a way that does not assert wall-clock timing.
