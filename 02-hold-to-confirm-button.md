---
name: hold-to-confirm-button
description: Button that fills green while held and only runs after the fill completes. Use for delete, sign out, save or commit.
---

# hold-to-confirm-button

## Prompt for the coding agent

Build a button that needs a 1200 ms hold. A green fill sweeps left to right while held. Letting go early drains it and nothing happens. When full, run the action once. A `done` state paints the whole button green to show success.

## Exact values (keep them)

- Hold time: 1200 ms, linear
- Fill color: #1FA971
- Release early: fill animates back to 0

## Build steps

1. Pass `holdMs = 1200` to `Jelly`.
2. Drive the fill from `LaunchedEffect(down)`, so releasing cancels it.
3. Skip the normal tap click when `holdMs > 0`.
4. After success, show `Jelly("Saved", done = true)`.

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
Jelly("Hold to save changes", busy, holdMs = 1200) { save() }
if (saved) Jelly("Saved", done = true) { saved = false }
```

## Pitfalls

- Do not fire the action on press.
- The accessibility click runs the action at once, with no hold.

## Done when

- [ ] Early release does nothing
- [ ] Full hold fires exactly once
