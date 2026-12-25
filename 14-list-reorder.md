---
name: list-item-reorder
description: Items glide to new positions when a list is filtered or changed. Use with search.
---

# list-item-reorder

## Prompt for the coding agent

Give every lazy list item a stable key and add `animateItem()` so filtering moves items smoothly.

## Exact values (keep them)

- Compose default animateItem specs

## Build steps

1. Set `key` on `items` or `itemsIndexed`.
2. Add `Modifier.animateItem()` to the item root.

## Reference code (copied from Cool Gits)

Shared colors, imports and `LocalMotion` are in `00-shared-setup.md`.

```kotlin
LazyColumn {
    itemsIndexed(shown, key = { _, f -> f }) { i, f ->
        Row(Modifier.animateItem().pop(i).fillMaxWidth().clip(Leaf)) { Text(f) }
    }
}
```

## Pitfalls

- Without unique keys nothing animates, and duplicate keys crash.
- This one ignores the motion switch.

## Done when

- [ ] Typing in search makes rows glide
