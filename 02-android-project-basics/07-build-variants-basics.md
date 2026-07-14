# Build Variants Basics

## 1. Goal

Understand **build types** (`debug` / `release`) and the idea of **product flavors**—how Android separates dev vs production builds, similar to RN dev vs release and Expo development builds.

## 2. Why This Matters for React Native Developers

RN: `__DEV__`, Metro dev bundle vs optimized release, `expo run:android --variant release`. Android makes this explicit in **Build Variants** panel. Compose debugging relies on `debug` builds; Play Store needs `release` signing and minification. Knowing the dropdown prevents “why is my build slow/fast different?” confusion.

## 3. React Native Mental Model

```bash
npx react-native run-android          # debug
npx react-native run-android --mode=release

# Expo
eas build --profile production
```

```typescript
if (__DEV__) {
  console.log('dev only');
}
```

JS bundle differs; native debuggable flag set in Gradle.

## 4. Jetpack Compose Mental Model

Default `app/build.gradle.kts`:

```kotlin
buildTypes {
    release {
        isMinifyEnabled = false
        proguardFiles(...)
    }
    debug {
        isDebuggable = true
    }
}
```

Studio: **Build Variants** tool window → select `debug` or `release`.

```kotlin
if (BuildConfig.DEBUG) {
    // dev-only paths
}
```

**Product flavors** (optional): `free` / `paid`, `staging` / `prod` dimensions—like white-label RN apps.

## 5. React Native vs Jetpack Compose Comparison

| Idea | React Native | Android variants |
|------|--------------|------------------|
| Dev build | debug + Metro | `debug` variant |
| Release | optimized bundle | `release` + R8/ProGuard optional |
| Dev flag | `__DEV__` | `BuildConfig.DEBUG` |
| Multiple apps from one repo | flavors/schemes | product flavors |
| Switch target | CLI flags | Build Variants dropdown |
| Signing | keystores in gradle | `signingConfigs` release |

## 6. Code Practice Setup

1. **View → Tool Windows → Build Variants** → confirm `debug` active for daily workbook use.
2. Paste Section 7; uses `BuildConfig.DEBUG`.

## 7. Copy-Paste Working Code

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
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.BuildConfig
import com.example.rncomposeworkbook.ui.theme.RnComposeWorkbookTheme

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RnComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    BuildVariantsScreen(Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
private fun BuildVariantsScreen(modifier: Modifier = Modifier) {
    val isDebug = BuildConfig.DEBUG
    val buildType = if (isDebug) "debug" else "release"
    Column(
        modifier = modifier.padding(24.dp).fillMaxSize(),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        Text("Build Variants", style = MaterialTheme.typography.headlineMedium)
        Text("Active build type: $buildType")
        Text("BuildConfig.DEBUG = $isDebug")
        Text("Use debug for workbook daily practice")
        if (isDebug) {
            Text("Like __DEV__ in React Native")
        }
    }
}
```

## 8. How to Run

Ensure **debug** variant selected → Run ▶. Optional advanced step: switch to **release** (may need signing config)—only if comfortable; debug is enough for screenshot.

## 9. Expected Output

`Active build type: debug`, `BuildConfig.DEBUG = true`, RN comparison line visible.

## 10. Practice Task

1. Open Build Variants panel; screenshot panel showing `debug` for `app` module (optional second image).
2. Add `Text("applicationId: ${BuildConfig.APPLICATION_ID}")` — requires `BuildConfig` field (generated from Gradle).
3. Read `buildTypes { }` block in `app/build.gradle.kts`; note `isMinifyEnabled` for release in Section 11.
4. Screenshot app UI in debug.

## 11. Practice Area

### My Practiced Code

```kotlin


```

### What I Changed

- 
- 
- 

## 12. Screenshot Proof

**Filename:** `02-android-project-basics-07-build-variants-basics.png`

## 13. Common Mistakes

- **Running release without signing config** — build fails; stay on debug for learning.
- **Assuming flavor exists** — default project has only build types, no flavors.
- **Editing wrong variant’s manifest merge** — check active variant in panel.
- **Confusing `BuildConfig.DEBUG` with emulator** — debug is compile-time build type.
- **Shipping debug APK** — large, debuggable; not for Play Store.

## 14. Summary

Build variants are Android’s formal debug/release split—`BuildConfig.DEBUG` is your `__DEV__`. Keep **debug** for workbook runs; understand **release** waits for signing and optimization when you ship.
