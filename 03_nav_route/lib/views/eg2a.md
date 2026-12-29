# `eg2a.dart` Companion Note

## Beginner story
This demo expands navigation by passing a selected question forward to a second page. The question page is the sender; `DecisionPage` is the receiver.

## Navigation flow
```text
QuestionPage
  choose index 0/1/2
  build DecisionPage(question[index])
  choose an answer
  pop back
```

The forward result is a `String` constructor argument. Answers are shown below, but this version does not send the answer back to `QuestionPage`.

## Key widgets/classes
- `QuestionPage`: holds a list of questions and creates buttons with `List.generate`.
- `Navigator.push`: pushes a `MaterialPageRoute`.
- `MaterialPageRoute.builder`: builds the destination widget.
- `DecisionPage`: receives `question` as a final field.
- `Row`, `Column`, `Center`: arrange and align the UI.
- `List.generate` and `.map(...).toList()`: build repeated widgets.

## Common mistakes
- A closure using `index` must use the correct List.generate iteration.
- A route builder should return the destination widget, not a new `MaterialApp`.
- `Navigator.pop(context)` goes back but cannot carry a value in this demo.
- Rows can overflow on very narrow screens; beginners should watch layout constraints.

## Practice ideas
1. Change the answer list to include “Cancel”.
2. Add another question and verify the index mapping.
3. Display the answer on the first page by adding a `Future` return value.
