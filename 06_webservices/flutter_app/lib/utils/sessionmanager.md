# Web services companion: sessionmanager

## Beginner theory
Flutter web clients send HTTP requests to servers and decode responses. Futures represent one result, streams represent repeated values, and FutureBuilder/StreamBuilder rebuild UI from async state.

## Code flow
The screen creates a request URL, awaits http.get/post/put/delete, decodes JSON or reads response.body, then refreshes a Future or stream and renders loading, error, or data.

## Source overview
- / A class to manage session tokens in shared preferences. Used for
- / keeping track of logged in users in eg3
- Method to check if a user is logged in (has an active session).
- Method to retrieve the session token.
- Method to set the session token.

## Key APIs and declarations
Key definitions in this file: `SessionManager`

## Lifecycle, async, database, or server concepts
Network work and widget disposal can overlap. Check mounted/context.mounted after awaits before navigation or setState. Streams and StreamControllers must be closed.

## Common mistakes
- Update state only after the underlying async operation has completed or failed.
- Check mounted/context.mounted after awaits before calling setState or navigating.
- Keep resource cleanup in dispose, close streams/controllers, cancel timers, and verify server/database values.
- Match names and types between the Dart/Python source and external JSON, routes, tables, or APIs.

## Practice ideas
- Add retry/error UI and status-code handling, or replace a fixed endpoint with a settings-controlled base URL.
