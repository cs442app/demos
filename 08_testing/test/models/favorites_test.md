# favorites_test.dart Companion Note

## Purpose
This is a unit test demo for the `Favorites` model.

## Flow
It creates a model, adds item 35, then asserts that 40 is present. That second number is a mismatch with the number passed to `add()`.

## Key APIs
- `package:test/test.dart`: provides `test` and `expect`.
- `group`: organizes related tests.
- `expect(actual, matcher)`: compares values.

## Expected behavior
As currently written, this test will fail because 35 is added but the test checks for 40.

## Common beginner mistakes
- Copying a number into setup and then checking a different number.
- Creating the model once outside tests and allowing earlier tests to change later ones.

## Practice ideas
- Fix the assertion to check 35.
- Add tests for removal and listener notification.
- Add a test that starts with an empty favorite list.
