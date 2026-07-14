# LaunchedEffect vs useEffect

## Goal

Run suspend work when keys change using `LaunchedEffect`.

## React Native Mental Model

`useEffect` runs side effects after render based on dependencies.

## Jetpack Compose Mental Model

`LaunchedEffect(key)` launches a coroutine scoped to the composition.

## Coming Next

This topic will be expanded into a full workbook lesson with explanation, comparison, copy-paste code, practice task, and screenshot proof.
