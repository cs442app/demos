# `eg1.dart` Companion Note

## Beginner story
This demo shows how `Flexible` and `Expanded` allocate space inside a `Flex`, `Row`, or `Column`. A red outer container holds three groups, and the inner flex uses `flexValues = [1, 1, 2]`.

## Layout flow
```text
Flex(direction = vertical)
  row/column of Flexible children
  row/column of Expanded children
  row/column mixing Flexible and Expanded
```

`Expanded` is a specialized `Flexible` that expands to fill the allocated space. `Flexible` may occupy only the space its child needs.

## Key widgets/classes
- `Flex`: base layout widget that accepts a chosen axis.
- `direction`: switches the outer and inner axes.
- `flex`: divides free space among flexible children.
- `Flexible`: allows a child to shrink or remain smaller.
- `Expanded`: forces a child to fill its allocated flexible space.
- `mainAxisAlignment.spaceEvenly`: spreads the outer children along the main axis.

## Common mistakes
- Changing `direction` alone does not change the demo's height or width in every parent.
- `Expanded` or `Flexible` placed outside a `Row`, `Column`, or `Flex` will not work correctly.
- Small flex values do not specify pixel widths; they set proportions.
- A child with fixed size can reveal the different behavior of Flexible and Expanded.

## Practice ideas
1. Try `Axis.horizontal` and describe the proportion changes.
2. Change flex values to `[1, 2, 3]`.
3. Replace one Container with a Text that has a minimum intrinsic size and observe the Flexible behavior.
