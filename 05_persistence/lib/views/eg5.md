# Web services companion: eg5

## Beginner theory
Flutter web clients send HTTP requests to servers and decode responses. Futures represent one result, streams represent repeated values, and FutureBuilder/StreamBuilder rebuild UI from async state.

## Code flow
The screen creates a request URL, awaits http.get/post/put/delete, decodes JSON or reads response.body, then refreshes a Future or stream and renders loading, error, or data.

## Source overview
- Demonstrates:
- - how to persist data to a database
- - how to manage asynchronous data loading
- - swipe-to-delete

## Key APIs and declarations
Key definitions in this file: `App5`, `CustomerList`, `_CustomerListState`, `OrderList`, `_OrderListState`

## Lifecycle, async, database, or server concepts
Network work and widget disposal can overlap. Check mounted/context.mounted after awaits before navigation or setState. Streams and StreamControllers must be closed.

## Common mistakes
- Update state only after the underlying async operation has completed or failed.
- Check mounted/context.mounted after awaits before calling setState or navigating.
- Keep resource cleanup in dispose, close streams/controllers, cancel timers, and verify server/database values.
- Match names and types between the Dart/Python source and external JSON, routes, tables, or APIs.

## Practice ideas
- Add retry/error UI and status-code handling, or replace a fixed endpoint with a settings-controlled base URL.
