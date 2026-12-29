# staggered.dart Companion Note

## Purpose
This file demonstrates a staggered explicit animation: several properties change at different points in one controller timeline.

## Flow
`StaggerDemo` creates a two-second `AnimationController`. Tapping runs `forward()` and then `reverse()`. `StaggerAnimation` builds opacity, width, height, padding, radius, and color tweens using overlapping or sequential intervals.

## Key APIs
- `TickerProviderStateMixin` and `AnimationController`: drive explicit animation.
- `CurvedAnimation` and `Interval`: choose a time slice and curve.
- `Tween` variants: convert controller progress into each property's type.
- `AnimatedBuilder`: rebuilds from the animation value.
- `timeDilation`: slows the demo for easier observation.

## Expected behavior
The container fades in, grows, moves, changes corners and color, then reverses over 2 seconds. `timeDilation = 10` makes the visible timeline intentionally 10× slower.

## Common beginner mistakes
- Forgetting `dispose()` for the controller.
- Starting an animation after the widget is disposed.
- Using intervals outside 0.0–1.0 or expecting all properties to animate simultaneously.

## Practice ideas
- Set `timeDilation` back to 1.
- Make the color animation run first.
- Add a rotation property with an interval.
