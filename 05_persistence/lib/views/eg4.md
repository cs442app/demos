# Web services companion: eg4

## Beginner theory
Flutter web clients send HTTP requests to servers and decode responses. Futures represent one result, streams represent repeated values, and FutureBuilder/StreamBuilder rebuild UI from async state.

## Code flow
The screen creates a request URL, awaits http.get/post/put/delete, decodes JSON or reads response.body, then refreshes a Future or stream and renders loading, error, or data.

## Source overview
- Demonstrates:
- - defining a model class that loads/serializes itself from/to JSON
- - the typical workflow of copying a file from the assets bundle to the
- data directory and writing changes there

## Key APIs and declarations
Key definitions in this file: `App4`, `PersonView`, `_PersonViewState`, `EditableListTile`

## Lifecycle, async, database, or server concepts
Network work and widget disposal can overlap. Check mounted/context.mounted after awaits before navigation or setState. Streams and StreamControllers must be closed.

## Common mistakes
- Update state only after the underlying async operation has completed or failed.
- Check mounted/context.mounted after awaits before calling setState or navigating.
- Keep resource cleanup in dispose, close streams/controllers, cancel timers, and verify server/database values.
- Match names and types between the Dart/Python source and external JSON, routes, tables, or APIs.

## Practice ideas
- Add retry/error UI and status-code handling, or replace a fixed endpoint with a settings-controlled base URL.
