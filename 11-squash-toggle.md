---
name: squash-toggle
description: Switch whose thumb stretches while travelling. Use for settings.
---

# squash-toggle

## Prompt for the coding agent

Build a capsule switch. The round thumb springs across and becomes wider while in the middle of the travel, then round again.

## Exact values (keep them)

- Track 68 x 38 dp, thumb 30 dp
- Positions 4 dp and 34 dp
- Stretch +12 dp between 6 and 32 dp
- Spring: damping 0.45, stiffness 300

## Build steps

1. Animate the thumb position with `animateDpAsState`.
2. Derive the stretch from the position.
3. Use `toggleable` with `Role.Switch`.

## Reference code (copied from Cool Gits)

Shared colors, imports and `LocalMotion` are in `00-shared-setup.md`.

```kotlin
@Composable fun SquashToggle(on: Boolean, set: (Boolean) -> Unit) {
  val x by animateDpAsState(if (on) 34.dp else 4.dp, spring(0.45f, 300f), label = "x")
  val stretch = if (x > 6.dp && x < 32.dp) 12.dp else 0.dp
  Box(Modifier.size(68.dp, 38.dp).clip(CircleShape).background(if (on) Sapphire else BabyBlue)
    .toggleable(on, role = Role.Switch, onValueChange = set)) {
    Box(Modifier.offset(x = x - stretch / 2, y = 4.dp).size(30.dp + stretch, 30.dp).clip(CircleShape).background(Cyan))
  }
}
```

## Usage

```kotlin
SquashToggle(dark, setDark)
```

## Pitfalls

- The stretch turns on and off at thresholds; it is not itself smoothed.

## Done when

- [ ] Thumb visibly stretches mid travel
