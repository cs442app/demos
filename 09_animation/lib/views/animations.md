# animations.dart Companion Note

## Purpose
This file compares standard widgets with Flutter's implicit animation widgets.

## Flow
A whole-page `GestureDetector` flips `_animToggle` on every tap. `AnimatedContainer`, `AnimatedOpacity`, `AnimatedPositioned`, and `AnimatedSwitcher` animate between two property values or child widgets.

## Key APIs
- `AnimatedContainer`: animates size and other container properties.
- `AnimatedOpacity`: animates visibility.
- `AnimatedPositioned`: animates position inside a Stack.
- `AnimatedSwitcher`: animates replacement of a child; keys identify the children.
- `Curves.ease` and `Duration`: control timing and speed.

## Expected behavior
Standard examples jump immediately. Animated examples smoothly resize, fade, move, or scale over 500 milliseconds after a tap.

## Common beginner mistakes
- Forgetting a `Duration` in an implicit animation widget.
- Changing a value without `setState()`.
- Reusing the same child key in `AnimatedSwitcher`, so Flutter cannot detect the replacement.

## Practice ideas
- Try `Curves.bounceOut` or `Curves.easeInOut`.
- Add a third state to the switcher.
- Measure the visual difference at a 100 ms and 2 second duration.
