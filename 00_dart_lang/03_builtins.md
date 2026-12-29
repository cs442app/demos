# 03 — Built-in Types and Collections

## Purpose
This file demonstrates strings, records, lists, sets, maps, collection spread syntax, and iteration.

## Story of the code
The program is divided into three sections. `strings()` creates and transforms text, `records()` stores small fixed groups of values, and `collections()` compares lists, sets, and maps and loops through each one.

## Important lines and concepts

### Strings
Strings are text. `+` joins strings, interpolation is usually simpler, and methods such as `substring`, `trim`, `contains`, and `indexOf` inspect or transform text.

```dart
String message = '$greeting $name';
int indexAlice = message.indexOf('Alice');
```

### Records
A record is a small immutable container with a fixed position and shape. Positional fields use `$1`, `$2`, and named fields use names:

```dart
(double x, double y) point2 = (3, 2);
({double x, double y}) point3 = (x: 3, y: 2);
```

Records are shape-sensitive: named fields and positional fields are not automatically interchangeable.

### Lists, sets, and maps
- **List:** Ordered items; access by numeric index.
- **Set:** Unordered unique values; adding a duplicate has no effect.
- **Map:** Pairs of keys and values; access with `map[key]`.
- **Spread `...`:** Copies elements from one collection into another.

The nested matrix examples show collections inside collections. A `List<List<int>>` has rows that are each lists.

## Execution/data flow
`main()` runs `strings()`, `records()`, and `collections()` in order. Inside loops, Dart takes one item at a time and executes the loop body repeatedly. Map iteration gives each entry with `key` and `value`.

## Key terms
- **Index:** Position of an item in an indexed collection.
- **Record:** A fixed, small group of values.
- **Spread:** Expansion of collection elements with `...`.
- **Key:** The lookup name used to find a map value.
- **Entry:** One key/value pair in a map.

## Common beginner mistakes
- Forgetting that string indexes start at `0`.
- Confusing record names with positional fields.
- Assuming a set keeps insertion order.
- Using a list index to find a map value instead of a key.
- Adding `42` to a list declared for strings.

## Practice ideas
1. Create a list of your three favorite foods and print it after adding and removing one item.
2. Make a set of numbers and verify that a duplicate is not added.
3. Build a map of student names and scores, then print each entry.
