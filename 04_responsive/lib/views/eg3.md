# `eg3.dart` Companion Note

## Beginner story
This demo reads device and platform information from `MediaQuery`. It turns a technical data map into a scrollable list of labels and values.

## Layout flow
```text
MediaQuery.of(context)
  read size, density, orientation, brightness
  combine with web/platform detection
  build ListView rows
```

The comments prefer `MediaQuery.sizeOf(context)` or `orientationOf(context)` over reading the whole `MediaQuery` object because narrower dependencies rebuild less work.

## Key widgets/classes
- `MediaQuery.of(context)`: obtains inherited device metrics.
- `sizeOf(context)`: gets logical width and height.
- `orientationOf(context)`: gets portrait or landscape.
- `devicePixelRatio`: physical density relationship.
- `platformBrightness`: requested light or dark mode.
- `kIsWeb`: distinguishes web from native platforms.
- `Platform.operatingSystem`: identifies native operating system.
- `ListView.builder`: efficiently builds data rows.

## Common mistakes
- `dart:io` is not available on all web builds; this file guards it with `kIsWeb`, but execution still requires care in conditional code.
- Logical pixels and physical pixels are different; `devicePixelRatio` converts between them.
- `MediaQuery.of(context)` makes a broader dependency than a specific property getter.
- The `Platform` name alone does not describe device category or screen size.

## Practice ideas
1. Add safe-area padding for system status areas.
2. Replace `MediaQuery.of` with specific `MediaQuery.sizeOf` and `orientationOf` calls.
3. Add a row that shows current text scale factor.
