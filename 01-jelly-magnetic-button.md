---
name: jelly-magnetic-button
description: Button that follows the finger like a magnet, tilts and stretches, then wobbles back like jelly. Use for any primary action button.
---

# jelly-magnetic-button

## Prompt for the coding agent

Build a pill button. While the finger is down and moving, the button follows it at a quarter of the distance, rotates a little in the direction of the pull, and stretches along the pull. Pressing squashes it wider and flatter. On release it springs back with a clear wobble.

## Exact values (keep them)

- Follow strength: 0.25 of finger distance
- Rotation: horizontal offset / 10 degrees
- Press: scaleX +0.06, scaleY -0.08
- Stretch: |x| / 500 and |y| / 300
- Press spring: damping 0.3, stiffness 300
- Return spring: damping 0.25, stiffness 250
- Tap cancels if the finger moved 40 px or more

## Build steps

1. Hold offset in an `Animatable(Offset.Zero, Offset.VectorConverter)`.
2. Handle gestures with `awaitEachGesture`; `snapTo` while dragging, `animateTo` on release.
3. Apply translation, rotation and scale in one `graphicsLayer`.
4. Add button role and click semantics, because a custom gesture is invisible to screen readers.

## Reference code (copied from Cool Gits)

Shared colors, imports and `LocalMotion` are in `00-shared-setup.md`.

```kotlin
/** Magnetic pull toward the finger, jelly spring on release. holdMs > 0 means hold to confirm. */
@Composable fun Jelly(text: String, busy: Boolean = false, holdMs: Int = 0, done: Boolean = false, onClick: () -> Unit) {
  val pos = remember { Animatable(Offset.Zero, Offset.VectorConverter) }
  val fill = remember { Animatable(0f) }
  var down by remember { mutableStateOf(false) }
  val press by animateFloatAsState(if (down) 1f else 0f, spring(0.3f, 300f), label = "press")
  val scope = rememberCoroutineScope()
  val motion = LocalMotion.current
  val grain = remember { java.util.Random(7).let { r -> List(220) { Offset(r.nextFloat(), r.nextFloat()) } } }
  val click by rememberUpdatedState(onClick)
  LaunchedEffect(down) {
    if (down && holdMs > 0) { fill.animateTo(1f, tween(holdMs, easing = LinearEasing)); click(); fill.snapTo(0f) }
    else fill.animateTo(0f)
  }
  Box(Modifier
    .graphicsLayer {
      translationX = pos.value.x; translationY = pos.value.y
      rotationZ = pos.value.x / 10f
      scaleX = 1f + press * 0.06f + kotlin.math.abs(pos.value.x) / 500f
      scaleY = 1f - press * 0.08f + kotlin.math.abs(pos.value.y) / 300f
    }
    .clip(CircleShape).background(if (done) SolidColor(Green) else Brush.linearGradient(listOf(Sapphire, Cornflower)))
    .drawBehind {
      drawRect(Green, size = size.copy(width = size.width * fill.value))
      drawPoints(grain.map { Offset(it.x * size.width, it.y * size.height) }, PointMode.Points, Cyan.copy(0.3f), 2f)
    }
    .semantics { role = Role.Button; onClick(text) { click(); true } }
    .pointerInput(busy, motion) {
      if (!busy) awaitEachGesture {
        val start = awaitFirstDown().position
        down = true
        var moved = 0f
        while (true) {
          val c = awaitPointerEvent().changes.first()
          if (!c.pressed) { if (holdMs == 0 && moved < 40f) click(); break }
          val d = c.position - start
          moved = maxOf(moved, d.getDistance())
          c.consume()
          if (motion) scope.launch { pos.snapTo(d * 0.25f) }
        }
        down = false
        scope.launch { pos.animateTo(Offset.Zero, spring(0.25f, 250f)) }
      }
    }
    .padding(horizontal = 22.dp, vertical = 12.dp), Alignment.Center) {
    if (busy) CircularProgressIndicator(Modifier.size(20.dp), Color.White, 2.dp)
    else Text(text, color = Color.White, fontFamily = Cool, fontSize = 16.sp)
  }
}
```

## Usage

```kotlin
Jelly("Upload") { upload() }
```

## Pitfalls

- The gesture consumes movement, so dragging on a button will not scroll a parent list.
- Do not replace the springs with `tween`; the wobble disappears.

## Done when

- [ ] Dragging pulls the button, and release wobbles back
- [ ] A normal tap still clicks once
- [ ] With motion off it no longer follows the finger (press squash stays)
