# 01 — Variables and Types

## Purpose
This file demonstrates Dart types, type inference, conversion, null safety, collections, generics, `final`, and `const`.

## Story of the code
`main()` visits four demonstrations in order. The simple-types section gives variables fixed types, the nullable section explores null safety, the complex-types section infers collection types, and the last section compares mutable and immutable declarations.

## Important lines and concepts

### Static types and inference
`int`, `double`, and `String` are explicit types. Dart prevents an integer from being assigned a double without conversion. `var` asks Dart to infer a type from the initial value:

```dart
var fpnum = 3.14; // inferred as double
```

For most conversion cases, use methods rather than casting:

```dart
inum = fpnum.toInt();
fpnum = inum.toDouble();
inum = int.parse(snum);
```

`as double` is a runtime type check/cast, not a general number-conversion method.

### Null safety
Modern Dart separates nullable and non-nullable types. `int n` means `n` normally may not contain `null`; `int? n` would allow null. The operator `n?.abs()` uses `null` safely, and `n ?? 0` supplies `0` when `n` is null.

### Collections and generics
List literal `[42, 3.14]` infers a useful common type. An empty list has an unknown type, while `<String>[]` explicitly means “a list containing only strings.” Generics add a type contract:

```dart
var listOfStr2 = <String>[];
listOfStr2.add('flutter');
```

### `var`, `final`, and `const`
- `var i = 42` lets `i` be reassigned to another integer.
- `final j = 42` may be assigned once. A final list can have its contents changed.
- `const k = 42` requires a compile-time constant and makes a collection deeply constant.
- `identical` checks whether two references point to the same object, not whether values merely compare equal.

## Execution/data flow
The calls in `main()` run one function at a time. Inside each function, variables are created, their types or values are printed, and the commented examples show experiments that can be uncommented when relevant.

## Key terms
- **Static type:** The type known by the Dart analyzer.
- **Type inference:** Dart chooses a type from surrounding values.
- **Null safety:** The compiler distinguishes values that may be `null`.
- **Generic:** A type parameter, such as `String` inside `List<String>`.
- **Runtime type:** The actual type returned by `runtimeType`.

## Common beginner mistakes
- Assuming `int` and `double` can be assigned freely.
- Trying to put `null` into a non-nullable variable.
- Using `as` when a conversion method is needed.
- Expecting `final` to make a list immutable. Use `const` for a compile-time immutable list.
- Calling a string method on an unknown or mixed-type list element.

## Practice ideas
1. Convert `442` from a `String` to an `int`, then back to a `String`.
2. Declare `String? nickname = null` and print `nickname ?? 'No nickname'`.
3. Make a `<int>[]`, try correct and incorrect additions, and observe the analyzer.
