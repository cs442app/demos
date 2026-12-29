# painter.dart Companion Note

## Purpose
This file creates a touch-drawing canvas using Flutter's custom painting API.

## Flow
`DrawingWidget` records pointer positions on `onPanUpdate`, converting global coordinates to local canvas coordinates. `onPanEnd` adds `null` to separate strokes. `Painter.paint()` draws a line or dot between consecutive valid points.

## Key APIs
- `GestureDetector`: receives pan updates and ends.
- `RenderBox.globalToLocal`: converts screen coordinates to local coordinates.
- `CustomPaint` and `CustomPainter`: provide a canvas to draw on.
- `Canvas.drawLine` and `drawPoints`: draw strokes.
- `shouldRepaint`: tells Flutter whether a new paint is needed.

## Expected behavior
Dragging across the screen draws blue rounded strokes. Lifting the finger begins a separate stroke on the next drag.

## Common beginner mistakes
- Drawing directly in `build()` instead of a `CustomPainter`.
- Forgetting `setState()` after adding points.
- Converting coordinates incorrectly.
- Returning `false` from `shouldRepaint` while the points list has changed.

## Practice ideas
- Add an eraser or clear button.
- Let users choose stroke color and width.
- Change `drawPoints` and `drawLine` behavior for smoother strokes.
