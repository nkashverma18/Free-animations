---
name: drifting-lights-background
description: Two soft radial lights slowly drifting behind the whole screen. Use for depth in dark or light mode.
---

# drifting-lights-background

## Prompt for the coding agent

Draw a base color, then two large radial gradients: one near the top moving left to right, one near the bottom moving the opposite way, very slowly.

## Exact values (keep them)

- 7000 ms per pass, reverse repeat
- Top orb: Sapphire 35%, y = 12% of height
- Bottom orb: BabyBlue (dark) or Periwinkle (light) 40%, y = 92%
- Radius = screen width

## Build steps

1. Apply the modifier to the root layout.
2. Read `t.value` only inside `drawBehind`.

## Reference code (copied from Cool Gits)

Shared colors, imports and `LocalMotion` are in `00-shared-setup.md`.

```kotlin
/** Two soft lights drifting behind everything. State is read only while drawing. */
@Composable fun Modifier.lights(dark: Boolean): Modifier {
  val t = if (LocalMotion.current) rememberInfiniteTransition(label = "l").animateFloat(0f, 1f,
    infiniteRepeatable(tween(7000), RepeatMode.Reverse), label = "t") else remember { mutableStateOf(0.5f) }
  return drawBehind {
    drawRect(if (dark) Night else Color.White)
    fun orb(color: Color, c: Offset) = drawCircle(Brush.radialGradient(listOf(color, color.copy(0f)), c, size.width), size.width, c)
    orb(Sapphire.copy(0.35f), Offset(size.width * t.value, size.height * 0.12f))
    orb((if (dark) BabyBlue else Periwinkle).copy(0.4f), Offset(size.width * (1f - t.value), size.height * 0.92f))
  }
}
```

## Usage

```kotlin
Column(Modifier.fillMaxSize().lights(dark)) { /* screen */ }
```

## Pitfalls

- An endless animation uses battery; keep the motion switch.

## Done when

- [ ] Text stays readable in both themes
