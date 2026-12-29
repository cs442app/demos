# transitions.dart Companion Note

## Purpose
This file demonstrates a custom page-route animation from one route to another.

## Flow
The “Next” button pushes `_buildPageRoute()`. `PageRouteBuilder` supplies an animation and `RotationTransition` rotates the incoming Page2 widget using a tween and curve.

## Key APIs
- `Navigator.of(context).push`: adds a route.
- `PageRouteBuilder`: customizes route transition behavior.
- `Tween` and `CurveTween`: map animation values and curves.
- `CurvedAnimation`: applies a curve to the route animation.
- `RotationTransition`: rotates its child as animation values change.

## Expected behavior
Page2 opens while its widget rotates into place. The app bar's back button removes it by normal Navigator behavior.

## Common beginner mistakes
- Returning the wrong widget from `pageBuilder`.
- Using a begin/end type that does not match the transition.
- Forgetting to pass `child` to the transition widget.

## Practice ideas
- Change rotation to fade or slide.
- Make Page2 disappear with a custom reverse transition.
- Add a second tween for scale and opacity.
