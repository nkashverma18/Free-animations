---
name: sliding-pill-navbar
description: Bottom bar with a springy pill that slides to the selected tab, by tap or swipe. Use for main navigation.
---

# sliding-pill-navbar

## Prompt for the coding agent

Build a three tab capsule bar. A filled pill sits under the selected icon and springs to the new tab. Tapping selects. Swiping across and releasing selects the tab under the finger.

## Exact values (keep them)

- Height 60 dp, pill inset 5 dp
- Spring: damping 0.55, stiffness 350
- Selected icon Cyan, others Cornflower

## Build steps

1. Compute tab width from `BoxWithConstraints`.
2. Animate only the pill x offset.
3. Add separate tap and horizontal drag detectors.

## Reference code (copied from Cool Gits)

Shared colors, imports and `LocalMotion` are in `00-shared-setup.md`.

```kotlin
@Composable fun Hotbar(page: String, back: GraphicsLayer, go: (String) -> Unit) {
  val tabs = listOf("home" to Icons.Rounded.Home, "settings" to Icons.Rounded.Settings, "profile" to Icons.Rounded.Person)
  val index = tabs.indexOfFirst { it.first == page }.coerceAtLeast(0)
  val nav by rememberUpdatedState(go)
  BoxWithConstraints(Modifier.fillMaxWidth().padding(vertical = 10.dp).height(60.dp).glass(back)) {
    val w = maxWidth / 3
    val x by animateDpAsState(w * index, if (LocalMotion.current) spring(0.55f, 350f) else snap(), label = "pill")
    Box(Modifier.offset(x = x).width(w).fillMaxHeight().padding(5.dp).clip(CircleShape).background(Sapphire))
    Row(Modifier.fillMaxSize()
      .pointerInput(Unit) { detectTapGestures { nav(tabs[(it.x * 3 / size.width).toInt().coerceIn(0, 2)].first) } }
      .pointerInput(Unit) {
        var last = 0f
        detectHorizontalDragGestures(onDragEnd = { nav(tabs[(last * 3 / size.width).toInt().coerceIn(0, 2)].first) }) { c, _ -> last = c.position.x }
      }) {
      tabs.forEachIndexed { i, t ->
        Box(Modifier.weight(1f).fillMaxHeight(), Alignment.Center) {
          Icon(t.second, t.first, tint = if (i == index && page == t.first) Cyan else Cornflower)
        }
      }
    }
  }
}
```

## Usage

```kotlin
Hotbar(stack.last(), back) { page -> stack.add(page) }
```

## Pitfalls

- During a swipe the pill does NOT follow the finger; it moves on release.
- Uses `glass(back)` from `07-liquid-glass.md`; replace with `background()` if not needed.

## Done when

- [ ] Tap and swipe both switch tabs
- [ ] System back returns the pill to the previous tab
