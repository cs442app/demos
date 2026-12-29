# `eg.dart` Companion Note

## Purpose

This file demonstrates a complex nested stateless UI and the separation of model data from widget code.

`MyApp` displays two groups: favorite foods and favorite programming languages. A `FavoriteItem` stores the information for one item, while `FavoriteWidget` decides how that item looks and behaves.

## Widget and state story

The UI has no changing state:

- `FavoriteItem` is an immutable data object.
- `FavoriteWidget` is a `StatelessWidget`.
- `MyApp` is a `StatelessWidget`.

`FavoriteItem` contains `name`, `description`, and `imagePath`. `FavoriteWidget` receives one item through a required constructor parameter named `item`.

The UI tree is:

- `Scaffold`
  - `AppBar`
  - `Column`
    - Heading
    - `SizedBox`
    - `Row` of `FavoriteWidget` objects
    - `SizedBox`
    - Heading
    - `SizedBox`
    - `Row` of `FavoriteWidget` objects

Each `FavoriteWidget` contains a `Container`, `Column`, `GestureDetector`, `Image.asset`, `SizedBox`, and `Text`.

## Execution flow

1. `MyApp.build` creates sets of `FavoriteItem` objects.
2. Flutter maps each set to a list of `FavoriteWidget` objects.
3. Those widgets are placed in horizontal `Row`s.
4. `FavoriteWidget.build` reads the item's fields and builds its UI.
5. Tapping a picture triggers `_showSnackBar`.
6. `ScaffoldMessenger.of(context)` finds the nearest `ScaffoldMessenger`.
7. `showSnackBar` displays `SnackBar` with the item's description for 500 milliseconds.

## Important classes and parameters

- `Set`: `_MyApp` uses const sets for the food and language data.
- `map(...)`: transforms every item into a `FavoriteWidget`.
- `toList()`: converts the mapped result into a list of widgets.
- `Row` + `Column`: nested layout widgets. `Row` arranges items horizontally; `Column` arranges them vertically.
- `CrossAxisAlignment.start`: aligns the column's children to its start.
- `Theme.of(context).textTheme`: reads theme text styles.
- `SizedBox(height: ...)`: adds fixed vertical spacing.
- `Image.asset`: loads an image using a path from the asset bundle.
- `GestureDetector`: adds tap behavior to a widget.
- `Container(padding: ...)`: adds space around its child.

## Key terms

- **Immutable data:** data that is not intended to change after construction.
- **Data/model:** the information about an object.
- **View/widget:** the code that displays that information.
- **BuildContext:** the location and inherited environment of a widget.
- **SnackBar:** a short message shown near the bottom of a screen.

## Common mistakes

- Missing asset declarations in `pubspec.yaml` can cause `Image.asset` to fail.
- A `StatelessWidget` cannot update itself because a tap alone; it needs state management or a parent to rebuild it.
- Do not confuse a model's `name` field with the widget's constructor parameter `item`.
- `GestureDetector` does not automatically provide visual feedback; `InkWell` or a button may be a better choice if feedback is needed.
- The data sets should contain unique items because a `Set` cannot store duplicate values.

## Practice ideas

1. Add a fourth food or language item.
2. Change one image size or text style.
3. Display the description below the name instead of only in the SnackBar.
4. Add a second field such as `category` to `FavoriteItem`.
5. Replace `GestureDetector` with `InkWell` and give it a splash color.
