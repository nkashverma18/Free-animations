---
name: shared-setup
description: Colors, imports, motion flag and dependencies every Cool Gits animation needs. Read this first.
---

# Shared setup

Stack: Kotlin, Jetpack Compose (BOM 2024.12.01), Kotlin 2.0.21 with the Compose plugin, minSdk 26, material3, material-icons-extended.

## Palette and motion flag

```kotlin
val Sapphire = Color(0xFF5465FF)
val Cornflower = Color(0xFF788BFF)
val BabyBlue = Color(0xFF9BB1FF)
val Periwinkle = Color(0xFFBFD7FF)
val Cyan = Color(0xFFE2FDFF)
val Night = Color(0xFF0C1033) // deep shade of sapphire for dark mode
val Green = Color(0xFF1FA971)
val Cool = FontFamily(android.graphics.Typeface.create("sans-serif-condensed", 0))
val LocalMotion = compositionLocalOf { true }
val Leaf = RoundedCornerShape(36.dp, 10.dp, 36.dp, 10.dp)
```

`Script` is Great Vibes placed in `res/font/great_vibes.ttf`: `val Script = FontFamily(Font(R.font.great_vibes))`.

## Imports

```kotlin
import androidx.compose.animation.animateContentSize
import androidx.compose.animation.core.*
import androidx.compose.foundation.*
import androidx.compose.foundation.gestures.*
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.*
import androidx.compose.ui.draw.*
import androidx.compose.ui.geometry.Offset
import androidx.compose.ui.graphics.*
import androidx.compose.ui.input.pointer.*
import androidx.compose.ui.semantics.*
import androidx.compose.ui.text.font.*
import androidx.compose.ui.unit.*
import kotlinx.coroutines.launch
import androidx.compose.foundation.selection.toggleable
import androidx.compose.foundation.text.BasicTextField
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.rounded.*
import android.graphics.RuntimeShader
import android.os.Build
import androidx.compose.ui.graphics.drawscope.translate
import androidx.compose.ui.graphics.layer.*
import androidx.compose.ui.layout.*
import androidx.compose.ui.text.TextStyle
import androidx.compose.foundation.shape.RoundedCornerShape
```

## Rules

- Read animated values inside `graphicsLayer` or `drawBehind` where the code does, so only drawing is redone.
- Keep spring values exactly. `spring(dampingRatio, stiffness)`: lower damping means more wobble.
