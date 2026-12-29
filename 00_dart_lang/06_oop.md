# 06 — Object-Oriented Programming

## Purpose
This file demonstrates classes, constructors, inheritance, getters/setters, mixins, operator overloading, and equality/identity.

## Story of the code
`Shape` provides a shared base type. `Circle` and `Rectangle` inherit from it and implement area calculations. `Square` reuses `Rectangle` with an initializer list. `Positioned` is a mixin that gives both circles and blobs an `(x, y)` position. `Foo` shows value-based equality as opposed to object identity.

## Important lines and concepts

### Classes and constructors
`Circle(this.radius)` is shorthand: it creates a `radius` field and assigns the constructor argument to it. Subclasses call their superclass constructor with `super(...)`.

### Getters and setters
A getter looks like a property but computes a value. A setter accepts a new property-like value:

```dart
double get diameter => radius * 2;
set diameter(double value) => radius = value / 2;
```

### Inheritance and mixins
`extends` creates an inheritance relationship. `Square` is a `Rectangle` and therefore also a `Shape`. `with Positioned` adds reusable position behavior without being the same as inheritance.

### Operator overloading
The `+` operator on `Circle` is customized to return a new circle with combined radii.

### Equality versus identity
`Foo == Foo` is overridden to compare `x` and `y`. `identical` checks whether both variables refer to exactly the same object.

```dart
foo1 == foo2 // true because values match
identical(foo1, foo2) // false for two separately created objects
```

For equal objects used in sets/maps, Dart should also return the same hash code. This demo uses `hashCode => x.hashCode ^ y.hashCode`.

## Execution/data flow
`main()` creates objects, calls methods and property operations, and uses `is` to test runtime types. The constructor chain initializes superclass fields before subclass setup.

## Key terms
- **Instance/object:** A concrete value created from a class.
- **Field:** Data stored inside an object.
- **Inheritance:** Reusing and extending a superclass.
- **Mixin:** A reusable bundle of fields and methods.
- **Getter/setter:** Property-like read and write behavior.
- **Identity:** Whether two references name the same object.
- **Equality:** Whether objects are considered meaningfully equal.

## Common beginner mistakes
- Forgetting `extends`, `super`, or `with` syntax.
- Overriding `==` without updating `hashCode`.
- Confusing equality (`==`) with identity (`identical`).
- Using the same field name or getter unexpectedly.
- Assuming any method can be overloaded; Dart supports selected operators.

## Practice ideas
1. Add a `perimeter` getter to `Rectangle`.
2. Make `Triangle` extend `Shape` and calculate its area.
3. Make `Foo` accept `const` construction and compare two const objects.
