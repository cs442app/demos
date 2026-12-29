# 04 — Loops, Branches, and Patterns

## Purpose
This demo shows repeated work with loops, decisions with if/switch statements, switch expressions, and Dart pattern matching.

## Story of the code
`main()` first repeats the numbers 0–4 using four loop styles. `branches()` chooses a message by comparing `x`, and generates a random score to demonstrate switch guard cases. `patterns()` tries to identify the shape of a value and also destructures a returned vector.

## Important lines and concepts

### Loops
- `for`: initialization, condition, and update are written together.
- `while`: repeats while a condition remains true.
- `do-while`: executes the body once before checking the condition.
- `for-in`: visits every item in a collection.

Every loop needs a change that can eventually make its condition false.

### Branches
`if/else if/else` checks branches in order. The switch in this file uses guard patterns such as `case >= 90`, so the selected case depends on a range.

The switch expression returns a value directly:

```dart
String? grade = switch (score) {
  100 || >= 90 => 'A',
  _ => null,
};
```

`_` is a catch-all pattern.

### Pattern matching
Switch cases can recognize:
- positional records: `(int x, int y)`
- named records: `(x: int a, y: int b)`
- lists: `[int x, int y]`
- maps: `{'x': int x, 'y': int y}`

Destructuring `var (x, y) = vectorAdd(...)` places the record fields into separate variables.

## Execution/data flow
The loop body runs repeatedly; after that, execution continues below the loop. The branch checks are evaluated from top to bottom until one succeeds. Pattern matching checks cases against the value's structure and types.

## Key terms
- **Iteration:** One pass through a loop.
- **Condition:** A boolean expression that decides whether to continue or branch.
- **Guard:** An extra constraint on a pattern, such as `>= 60`.
- **Destructuring:** Extracting values from a record or collection.
- **Pattern:** A shape/type description used to inspect a value.

## Common beginner mistakes
- Forgetting `i++`, causing an endless `while` loop.
- Using `=` instead of `==` in conditions.
- Missing `break` in a statement switch.
- Testing a record type incorrectly or changing `p` to a shape with a different data pattern.
- Assuming a map pattern matches every map; each required key and type must match.

## Practice ideas
1. Print 1–10 with each of `for`, `while`, and `for-in`.
2. Change `x` and predict which if/else branch runs.
3. Add a record pattern for `(int x, int y, int z)` and test a three-value record.
