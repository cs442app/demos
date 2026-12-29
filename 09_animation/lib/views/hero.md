# hero.dart Companion Note

## Purpose
This file shows a shared-element Hero animation while navigating between two pages.

## Flow
Page1 and Page2 both contain a `Hero` with the tag `imageHero`. Tapping Next pushes Page2, and Flutter animates the same tagged element from its first size and position to the second.

## Key APIs
- `Hero`: marks a shared visual element.
- Matching `tag`: connects the source and destination Heroes.
- `Navigator.push` and `MaterialPageRoute`: open Page2.

## Expected behavior
The 100-pixel image grows to 200 pixels and flies to the center of Page2 rather than appearing as a normal new widget.

## Common beginner mistakes
- Using duplicate tags in the same route.
- Giving matching tags to unrelated widgets.
- Pushing without a standard route or custom Hero-aware transition.

## Practice ideas
- Add a Hero around a text title.
- Add a second Hero on a list and detail page.
- Give the destination image rounded corners and test tag consistency.
