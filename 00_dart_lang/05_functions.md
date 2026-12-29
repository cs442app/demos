# 05 — Functions

## Purpose
This file demonstrates positional and named parameters, anonymous functions, higher-order functions, HTTP callbacks, and closures.

## Story of the code
`main()` shows several function techniques. One character-sheet function accepts optional positional values. Another requires a named `name` and accepts optional named values. The anonymous-functions section stores functions in variables and calls them later. The higher-order section passes functions into `map` and `filter`. Finally, `makeAdder()` creates a closure that remembers a random number.

## Important lines and concepts

### Parameters
Square brackets make positional parameters optional:

```dart
void printCharacterSheet(String name, [int hp = 100, String? ability])
```

Curly braces make parameters named. `required` means a named argument must be supplied.

### Anonymous functions and function types
An anonymous function has no separate name:

```dart
var fn3 = (int x) => x * 2;
```

`=>` is a short arrow-body; the value after it is returned. `int Function(int)` describes a function that takes an int and returns an int.

### Higher-order functions
A higher-order function takes or returns another function. `map` transforms each item, while `filter` keeps items accepted by a predicate.

```dart
final pairs = map(list, (s) => (s.length, s));
```

The final HTTP chain handles a network response asynchronously, but it is explained more thoroughly in `07_async.md`.

### Closures
`makeAdder()` creates a local `x` and returns a function that uses it. That returned function keeps `x` available even after `makeAdder()` has finished.

## Execution/data flow
Arguments are copied into parameters when a function is called. Higher-order functions call their supplied callback once per relevant item. In `makeAdder`, the random `x` is captured; every later call to `adder(y)` adds that same captured value.

## Key terms
- **Optional parameter:** A parameter that may be omitted.
- **Named argument:** An argument identified by name, such as `hp: 50`.
- **Callback:** A function passed to another function.
- **Predicate:** A callback that returns `true` or `false`.
- **Closure:** A function that remembers variables from its surrounding scope.
- **Lexical scope:** Rules that determine which variables code can access.

## Common beginner mistakes
- Mixing positional and named parameter syntax.
- Forgetting `required` named parameters.
- Returning a value from a callback that returns `void`.
- Calling a closure after losing track of the value it captured.
- Using `map` and forgetting that it returns a new list-like result rather than modifying the original.

## Practice ideas
1. Add an optional `mana` parameter to the positional character-sheet function.
2. Write an anonymous function that doubles a string length and pass it to `map`.
3. Create `makeMultiplier(factor)` and have it return a closure that multiplies an input.
