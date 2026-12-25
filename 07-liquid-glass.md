---
name: liquid-glass
description: Real liquid glass with rim refraction and color fringing, using an AGSL shader. Use for a floating navigation bar over scrolling content.
---

# liquid-glass

## Prompt for the coding agent

Build a capsule that shows the content behind it, bent inward near its rim with a slight red and blue split, a faint tint and a bright top border. The middle stays almost undistorted.

## Exact values (keep them)

- Rim starts at 35% of radius
- Bend: e * e * radius * 0.7
- Color split: 6 px
- Highlight: 0.08 white at the rim
- Tint: Periwinkle 16%
- Border: 1 dp, Cyan 80% to Sapphire 20%

## Build steps

1. Record the screen content into a `GraphicsLayer` with `drawWithContent`.
2. Draw the glass as a sibling ON TOP of that content, never inside it.
3. In the glass, re-record the backdrop shifted by the glass position.
4. Set a `RuntimeShader` render effect on API 33+.

## Reference code (copied from Cool Gits)

Shared colors, imports and `LocalMotion` are in `00-shared-setup.md`.

```kotlin
private const val LENS = """
uniform shader content; uniform float2 size;
half4 main(float2 p) {
  float r = size.y * 0.5;
  float2 n = p - float2(clamp(p.x, r, size.x - r), r);
  float d = length(n);
  float e = smoothstep(r * 0.35, r, d);
  float2 dir = n / max(d, 0.001);
  float2 q = p - dir * e * e * r * 0.7;
  half4 c = content.eval(q);
  c.r = content.eval(q - dir * e * 6.0).r;
  c.b = content.eval(q + dir * e * 6.0).b;
  return c + half4(0.08) * e;
}
"""

/** Liquid glass: redraws what is behind, bent at the rim (Android 13+). */
@Composable fun Modifier.glass(back: GraphicsLayer): Modifier {
  val layer = rememberGraphicsLayer()
  var at by remember { mutableStateOf(Offset.Zero) }
  val shader = remember { if (Build.VERSION.SDK_INT >= 33) RuntimeShader(LENS) else null }
  return onGloballyPositioned { at = it.positionInRoot() }.clip(CircleShape).drawBehind {
    layer.record { translate(-at.x, -at.y) { drawLayer(back) } }
    if (Build.VERSION.SDK_INT >= 33 && shader != null) {
      shader.setFloatUniform("size", size.width, size.height)
      layer.renderEffect = android.graphics.RenderEffect.createRuntimeShaderEffect(shader, "content").asComposeRenderEffect()
    }
    drawLayer(layer)
    drawRect(Periwinkle.copy(0.16f))
  }.border(1.dp, Brush.verticalGradient(listOf(Cyan.copy(0.8f), Sapphire.copy(0.2f))), CircleShape)
}

// In the screen, on the content that sits BEHIND the glass:
// val back = rememberGraphicsLayer()
// Modifier.drawWithContent { back.record { this@drawWithContent.drawContent() }; drawLayer(back) }.lights(dark)
// Then, as a sibling above it:
// Box(Modifier.height(60.dp).glass(back))
```

## Pitfalls

- Below Android 13 there is no refraction, only the tinted capsule.
- The content must scroll under the glass, or there is nothing to bend.
- Recording the glass inside its own backdrop causes a draw loop.

## Done when

- [ ] Cards visibly bend at the rim while scrolling on Android 13+
