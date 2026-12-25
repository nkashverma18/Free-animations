---
name: expanding-search
description: Round search button that stretches into a full search bar. Use to save header space.
---

# expanding-search

## Prompt for the coding agent

Show a 52 dp circle with a search icon. On tap it springs open to full width with a text field and a close icon. Closing clears the query.

## Exact values (keep them)

- Size 52 dp
- Spring: damping 0.6, stiffness 260
- Background: Sapphire 25%

## Build steps

1. Animate a 0 to 1 fraction and map it to width.
2. Clamp the fraction, because springs overshoot.

## Reference code (copied from Cool Gits)

Shared colors, imports and `LocalMotion` are in `00-shared-setup.md`.

```kotlin
@Composable fun SearchPill(q: String, set: (String) -> Unit) {
  var open by remember { mutableStateOf(false) }
  val part by animateFloatAsState(if (open) 1f else 0f, spring(0.6f, 260f), label = "w")
  BoxWithConstraints(Modifier.fillMaxWidth()) {
    Row(Modifier.width(52.dp + (maxWidth - 52.dp) * part.coerceIn(0f, 1f)).height(52.dp).clip(CircleShape)
      .background(Sapphire.copy(0.25f)), verticalAlignment = Alignment.CenterVertically) {
      IconButton({ open = !open; if (!open) set("") }) {
        Icon(if (open) Icons.Rounded.Close else Icons.Rounded.Search, "Search")
      }
      if (open) BasicTextField(q, set, Modifier.weight(1f), singleLine = true,
        textStyle = LocalTextStyle.current.copy(color = LocalContentColor.current), cursorBrush = SolidColor(Cornflower))
    }
  }
}
```

## Usage

```kotlin
var q by remember { mutableStateOf("") }
SearchPill(q) { q = it }
```

## Pitfalls

- The field does not take keyboard focus by itself; the user taps it.

## Done when

- [ ] Opens, filters, closes and clears
