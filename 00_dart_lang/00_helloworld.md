# 00 — Hello World

## Purpose
This is the smallest complete Dart program. It shows the required `main` entry point, a custom function, a parameter, and printed text.

## Story of the code
When Dart starts this file, it looks for `main()` and runs it. `main()` calls `greet('World')`, passing `"World"` into the `name` parameter. `greet` uses string interpolation to build `"Hello, World!"`, and `print` sends that text to the console.

```dart
void main() {
  greet('World');
}
```

Execution flow is:

1. Start at `main`.
2. Call `greet` with `"World"`.
3. Build `Hello, World!`.
4. Print the result.

## Important lines and concepts
- `void` means a function does not return a useful value.
- `main()` is the program's starting point.
- `greet(String name)` receives a `String` named `name`.
- `$name` inserts the value of `name` into a string.
- `print(...)` displays text in the console.
- `{}` contains the statements that belong to a function.

## Key terms
- **Function:** A reusable named block of code.
- **Parameter:** An input received by a function.
- **Argument:** The actual value passed to a parameter, such as `"World"`.
- **String interpolation:** Putting a variable's value inside a string with `$variable`.

## Common beginner mistakes
- Forgetting to define `main`, or misspelling `void main()`.
- Missing semicolons, parentheses, or braces.
- Passing a number when the function expects `String`.
- Writing `$name.toUpperCase()` instead of `${name.toUpperCase()}` for expressions.

## Practice ideas
1. Change `"World"` to your name and run the program.
2. Add a second parameter or call `greet` twice.
3. Print a message that includes both name and a hobby using interpolation.
