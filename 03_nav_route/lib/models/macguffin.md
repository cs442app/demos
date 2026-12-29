# `lib/models/macguffin.dart` Companion Note

## Beginner story
`MacGuffin` is a small data model used by the list-and-detail navigation demos. It represents one item with a name and an optional description.

## Model flow
The list screen creates many `MacGuffin` objects. An edit screen receives one object, makes a copy, and changes the copy. Later examples compare or send that copy back, while provider-based code updates a shared collection.

## Key classes and features
- `MacGuffin`: stores `name` and nullable `description`.
- `MacGuffin(...)`: the normal constructor; `name` is required.
- `MacGuffin.from(...)`: a copy constructor that creates a separate object with copied values.
- `operator ==`: defines when two `MacGuffin` objects are considered equal.
- `hashCode`: supports sets and maps consistently with `==`.
- `description`: `null` means no description was supplied.

## Common mistakes
- Editing the original object prevents a real cancel behavior.
- If `==` compares fields, two objects with the same values can represent the same data.
- If you override `==`, override `hashCode` too.
- Forgetting `required` or the constructor type may cause compile-time null or argument errors.

## Practice ideas
1. Add a `completed` boolean and update equality and copy constructor.
2. Add a third field such as `category`.
3. In the demo, replace a description with a default string and observe how the UI changes.
