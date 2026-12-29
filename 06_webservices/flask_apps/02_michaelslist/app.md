# Flask companion: app

## Beginner theory
A web route maps an HTTP method and URL to Python code. JSON converts structured request and response data; databases and in-memory dictionaries provide server-side storage.

## Code flow
Server startup creates Flask/app state and database tables if needed. Each route receives a request, reads parameters or JSON, performs work, and returns jsonify data or an HTTP status.

## Source overview
- A web app that allows you to create, read, update, and delete posts,
- which are maintained in memory.
- A Post object represents a single post.

## Key APIs and declarations
Key definitions in this file: `Post`, `__init__`, `index`, `list_posts`, `create_post`, `get_post`, `update_post`, `not_found`

## Lifecycle, async, database, or server concepts
Server memory lasts only while the process runs unless data is stored in SQLite or another database. Authentication decorators must run before protected route logic.

## Common mistakes
- Update state only after the underlying async operation has completed or failed.
- Check mounted/context.mounted after awaits before calling setState or navigating.
- Keep resource cleanup in dispose, close streams/controllers, cancel timers, and verify server/database values.
- Match names and types between the Dart/Python source and external JSON, routes, tables, or APIs.

## Practice ideas
- Add input validation and a new endpoint; for the database app, move the JWT secret to environment configuration.
