---
name: skeleton-loading
description: Pulsing placeholder cards shaped like the real content. Use for every loading state.
---

# skeleton-loading

## Prompt for the coding agent

While data loads, show four placeholder cards with the same leaf shape and height as the real cards, each with a short title bar. Pulse their opacity.

## Exact values (keep them)

- Alpha 0.2 to 0.6, 800 ms, reverse repeat
- Card height 104 dp, gap 14 dp
- Title bar widths 60% and 40%, height 18 dp
- Motion off: fixed alpha 0.35

## Build steps

1. Match the shape of the real content, not a generic spinner.
2. Animate with `rememberInfiniteTransition`.

## Reference code (copied from Cool Gits)

Shared colors, imports and `LocalMotion` are in `00-shared-setup.md`.

```kotlin
@Composable fun Skeleton() {
  val moving by rememberInfiniteTransition(label = "s").animateFloat(0.2f, 0.6f,
    infiniteRepeatable(tween(800), RepeatMode.Reverse), label = "a")
  val a = if (LocalMotion.current) moving else 0.35f
  Column(verticalArrangement = Arrangement.spacedBy(14.dp)) {
    repeat(4) {
      Box(Modifier.fillMaxWidth().height(104.dp).clip(Leaf).background(BabyBlue.copy(a)).padding(22.dp)) {
        Box(Modifier.fillMaxWidth(if (it % 2 == 0) 0.6f else 0.4f).height(18.dp).clip(CircleShape).background(Periwinkle.copy(a)))
      }
    }
  }
}
```

## Usage

```kotlin
if (files == null) Skeleton() else FileList(files)
```

## Pitfalls

- Remove the skeleton as soon as data or an error arrives.

## Done when

- [ ] Layout does not jump much when real content appears
