# 02 — Operators

## Purpose
This demo prints the result of Dart's arithmetic, relational, logical, assignment, increment/decrement, ternary, and cascade operators.

## Story of the code
The program uses `a = 10` and `b = 3` to demonstrate calculations. It then uses booleans for logic, modifies `c` and `d`, chooses a maximum value, and adds several values to a list with cascade notation.

## Important lines and concepts
- `/` creates a `double`; `~/` performs integer division.
- Relational operators such as `==`, `!=`, `<`, and `>=` produce `bool` values.
- `&&` means both conditions are true; `||` means at least one is true; `!` reverses true/false.
- Assignment shortcuts change and save a value:

```dart
c += 5; // same as c = c + 5
c ~/= 3;
```

- `d++` is an increment, and `d--` is a decrement.
- The ternary expression is a compact if/else:

```dart
int max = e > f ? e : f;
```

- Cascade notation `..` repeatedly calls methods on the same object:

```dart
list..add(6)..add(7);
```

## Execution/data flow
Statements execute in top-to-bottom order. After each assignment, later print statements use the newly changed value. The ternary operator evaluates only the branch it needs, and the cascade chain finishes before `print(list)`.

## Key terms
- **Operand:** A value operated on, such as `10` in `10 + 3`.
- **Boolean:** A `true` or `false` value.
- **Ternary operator:** A three-part conditional expression: condition, then-value, else-value.
- **Cascade:** Method calls chained onto the same object.

## Common beginner mistakes
- Using `=` for comparison instead of `==`.
- Confusing `/` with `~/`.
- Writing logical expressions with `&` or `|` instead of `&&` or `||` for booleans.
- Expecting a ternary expression to contain statements rather than values.
- Forgetting that `d++` has higher value-changing behavior and should be used carefully in larger expressions.

## Practice ideas
1. Change `a` and `b` and predict each arithmetic result.
2. Replace the ternary expression with an if/else that chooses the smaller number.
3. Rewrite the cascade section using separate `add` calls and compare readability.
