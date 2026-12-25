---
name: motion-on-off-switch
description: One setting that turns the main animations off. Use to reduce lag or motion.
---

# motion-on-off-switch

## Prompt for the coding agent

Provide a `LocalMotion` boolean from the app root, save it, and have animations read it.

## Exact values (keep them)

- Default: on

## Build steps

1. Store the value in preferences.
2. Provide it with `CompositionLocalProvider`.
3. Check `LocalMotion.current` in each animation.

## Reference code (copied from Cool Gits)

Shared colors, imports and `LocalMotion` are in `00-shared-setup.md`.

```kotlin
var motion by remember { mutableStateOf(store.getBoolean("motion", true)) }
CompositionLocalProvider(LocalMotion provides motion) {
    App(setMotion = { motion = it; store.edit().putBoolean("motion", it).apply() })
}
```

## Pitfalls

- In Cool Gits it covers: drag follow, skeleton pulse, lights, pill spring, pop-in, tilt and page transition.
- It does not cover: press squash, hold fill, squash toggle, expanding search, list reorder.

## Done when

- [ ] Turning it off stops the background and pop-in at once or on next screen
