# Resources Folder Explained

## 1. Goal

Navigate `res/`—strings, colors, themes, drawables, mipmaps—and load them in Compose, mapping to assets and `StyleSheet` constants in React Native.

## 2. Why This Matters for React Native Developers

RN often hardcodes strings in TS or uses `i18n` JSON. Android expects **typed resources** in `res/values/` and images in `drawable`/`mipmap`. Compose reads them via `stringResource()`, `R.drawable`, etc. Wrong resource name or folder qualifier breaks build at compile time—not runtime like a missing JS import.

## 3. React Native Mental Model

```typescript
// Inline
<Text>Hello</Text>

// Or constants
const COLORS = { primary: "#6200ee" };

// Images
<Image source={require('./assets/logo.png')} />
```

```json
// app.json icon paths for Expo
```

Assets live in repo freely; bundler resolves `require`.

## 4. Jetpack Compose Mental Model

```text
res/
├── values/strings.xml
├── values/colors.xml
├── values/themes.xml
├── drawable/ic_launcher_foreground.xml
└── mipmap-*/ic_launcher.png
```

```kotlin
Text(stringResource(R.string.workbook_greeting))
Text(color = colorResource(R.color.workbook_accent))
```

- **`R`** — generated class from resources (namespace-aware)
- Qualifiers: `values-es/`, `drawable-night/` (localization / themes later)

## 5. React Native vs Jetpack Compose Comparison

| RN | Android `res/` |
|----|----------------|
| `require('./img.png')` | `R.drawable.img` / `painterResource` |
| String in component | `@string/name` / `stringResource` |
| `StyleSheet` colors | `colors.xml` + `MaterialTheme` |
| `app.json` icon | `mipmap/ic_launcher` |
| `i18n` JSON | `values-xx/strings.xml` |
| Metro asset hash | compiled into APK resources |

## 6. Code Practice Setup

1. Open `res/values/strings.xml`.
2. Add a string entry (practice task) before run.
3. Paste Section 7 code referencing `R.string`.

## 7. Copy-Paste Working Code

Add to `res/values/strings.xml` inside `<resources>`:

```xml
<string name="workbook_greeting">Hello from res/values/strings.xml</string>
<string name="workbook_subtitle">Resources ≈ RN strings + assets</string>
```

`MainActivity.kt`:

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.res.stringResource
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.R
import com.example.rncomposeworkbook.ui.theme.RnComposeWorkbookTheme

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RnComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    ResourcesScreen(Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
private fun ResourcesScreen(modifier: Modifier = Modifier) {
    Column(
        modifier = modifier.padding(24.dp).fillMaxSize(),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        Text("Resources Folder", style = MaterialTheme.typography.headlineMedium)
        Text(stringResource(R.string.workbook_greeting))
        Text(stringResource(R.string.workbook_subtitle))
        Text("app_name: ${stringResource(R.string.app_name)}")
    }
}
```

## 8. How to Run

Add XML strings → Sync/Build → Run ▶. Missing `workbook_greeting` causes compile error—good practice finding typos early.

## 9. Expected Output

Three resource-backed strings; `app_name` matches manifest launcher label source.

## 10. Practice Task

1. Add `workbook_learned_from` string: `React Native`.
2. Display it in a fourth `Text`.
3. Open `mipmap` folder; note launcher icon filename in Section 11.
4. Change `workbook_greeting` text; rerun without Kotlin changes—see string-only update.
5. Screenshot.

## 11. Practice Area

### My Practiced Code

```kotlin


```

### What I Changed

- 
- 
- 

## 12. Screenshot Proof

**Filename:** `02-android-project-basics-06-resources-folder-explained.png`

## 13. Common Mistakes

- **Invalid XML in strings.xml** — unescaped `&` or apostrophes; use `\'` or CDATA.
- **Wrong R import** — must be your namespace `com.yourapp.R`.
- **Drawable in wrong folder** — vectors in `drawable`, launcher in `mipmap`.
- **Hardcoding strings in Kotlin for user-facing text** — prefer `res/values` for i18n readiness.
- **Forgetting rebuild after XML add** — Studio usually picks up; if not, rebuild.

## 14. Summary

`res/` is RN strings + image assets with compile-time IDs. Use `stringResource(R.string.*)` in Compose like you might use i18n keys—start with `strings.xml` and launcher mipmaps, expand to colors and drawables as UI grows.
