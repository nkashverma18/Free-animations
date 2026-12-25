---
name: page-transition
description: New screen slides in from the right with a fade while the old one fades out. Use for in-app navigation.
---

# page-transition

## Prompt for the coding agent

When the page changes, slide the new page in from one third of the width while fading in, and fade out the old page. With motion off, swap instantly.

## Exact values (keep them)

- Slide from width / 3
- Default Compose fade and slide specs

## Build steps

1. Keep a back stack list.
2. Wrap the page area in `AnimatedContent` keyed on the top entry.
3. Handle system back with `BackHandler`.

## Reference code (copied from Cool Gits)

Shared colors, imports and `LocalMotion` are in `00-shared-setup.md`.

```kotlin
val stack = remember { mutableStateListOf("home") }
BackHandler(stack.size > 1) { stack.removeAt(stack.lastIndex) }

AnimatedContent(stack.last(), Modifier.weight(1f).padding(top = 16.dp),
      transitionSpec = { if (motion) slideInHorizontally { it / 3 } + fadeIn() togetherWith fadeOut() else EnterTransition.None togetherWith ExitTransition.None }, label = "page") { page ->
    Screen(page)
}
```

## Pitfalls

- Back uses the same right-to-left entry; there is no reverse direction.

## Done when

- [ ] Every page change animates
- [ ] Back returns to the previous page
