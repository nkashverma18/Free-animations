---
name: finger-tilt-card
description: Card leans in 3D toward where it is pressed. Use on large tappable cards.
---

# finger-tilt-card

## Prompt for the coding agent

On press, rotate the card up to about 4.5 degrees toward the touch point and shrink it slightly. Release springs it flat.

## Exact values (keep them)

- Rotation factor: 9 degrees per unit (position runs -0.5 to 0.5)
- Shrink up to 4%
- Spring: damping 0.3, stiffness 300

## Build steps

1. Track press position relative to the center.
2. Do not consume events, so click and scroll keep working.

## Reference code (copied from Cool Gits)

Shared colors, imports and `LocalMotion` are in `00-shared-setup.md`.

```kotlin
/** Card leans toward the finger. Does not consume, so click and scroll still work. */
@Composable fun Modifier.tilt(): Modifier {
  var at by remember { mutableStateOf(Offset.Zero) }
  val motion = LocalMotion.current
  val lean by animateOffsetAsState(at, spring(0.3f, 300f), label = "tilt")
  return graphicsLayer {
    rotationY = lean.x * 9f; rotationX = -lean.y * 9f
    val s = 1f - 0.04f * minOf(1f, lean.getDistance() * 2f); scaleX = s; scaleY = s
  }.pointerInput(motion) {
    if (motion) awaitEachGesture {
      val d = awaitFirstDown(requireUnconsumed = false).position
      at = Offset(d.x / size.width - 0.5f, d.y / size.height - 0.5f)
      waitForUpOrCancellation()
      at = Offset.Zero
    }
  }
}
```

## Usage

```kotlin
Box(Modifier.tilt().fillMaxWidth().height(112.dp).clip(Leaf).clickable { open() })
```

## Pitfalls

- Put `tilt()` before `clip` and `background` so the whole card moves.

## Done when

- [ ] Pressing each corner leans a different way
- [ ] Scrolling still works
