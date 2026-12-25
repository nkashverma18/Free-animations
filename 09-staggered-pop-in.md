---
name: staggered-pop-in
description: List items rise, fade and grow into place one after another. Use when a list first appears.
---

# staggered-pop-in

## Prompt for the coding agent

Each item starts 120 px lower, transparent and slightly narrow, then springs into place 60 ms after the one before.

## Exact values (keep them)

- Delay: 60 ms per item, capped at item 6
- Spring: damping 0.55, stiffness 220
- Start: y +120 px, alpha 0, scaleX 0.85

## Build steps

1. Add `.pop(index)` to each item.
2. Cap the delay so long lists do not wait.

## Reference code (copied from Cool Gits)

Shared colors, imports and `LocalMotion` are in `00-shared-setup.md`.

```kotlin
/** Springs into place, one item after another. */
@Composable fun Modifier.pop(i: Int): Modifier {
  val motion = LocalMotion.current
  val p = remember { Animatable(if (motion) 0f else 1f) }
  LaunchedEffect(Unit) { kotlinx.coroutines.delay(minOf(i, 6) * 60L); p.animateTo(1f, spring(0.55f, 220f)) }
  return graphicsLayer { alpha = p.value.coerceIn(0f, 1f); translationY = (1f - p.value) * 120f; scaleX = 0.85f + 0.15f * p.value }
}
```

## Usage

```kotlin
itemsIndexed(repos, key = { _, r -> r }) { i, r -> RepoCard(r, Modifier.pop(i)) }
```

## Pitfalls

- In a lazy list, items pop again when scrolled back into view.

## Done when

- [ ] Items arrive in order with a small bounce
