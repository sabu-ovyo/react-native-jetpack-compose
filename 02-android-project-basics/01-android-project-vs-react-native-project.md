# Android Project vs React Native Project

## 1. Goal

Compare the **shape** of a native Android Compose project to a React Native repo so you know what disappeared (Metro, `App.tsx`) and what expanded (`app/`, Gradle, manifest) when you switch stacks.

## 2. Why This Matters for React Native Developers

RN feels like one JavaScript tree with native folders attached. A Compose project **is** the native Android app—no JS runtime in the middle. Misplacing expectations (“where is hot reload?”, “where is package.json?”) causes friction; this lesson names the mapping once.

## 3. React Native Mental Model

```text
my-app/
├── App.tsx              ← daily entry
├── src/
├── package.json         ← deps + scripts
├── metro.config.js
├── android/             ← generated native shell
└── ios/
```

You think: **JS bundle + native host**.

```bash
npm start          # Metro
npm run android    # build + install android/
```

## 4. Jetpack Compose Mental Model

```text
RnComposeWorkbook/
├── app/
│   ├── build.gradle.kts    ← module deps + applicationId
│   └── src/main/
│       ├── MainActivity.kt ← daily entry
│       ├── AndroidManifest.xml
│       └── res/
├── build.gradle.kts
└── settings.gradle.kts
```

You think: **compiled Kotlin app**—Gradle is npm + Metro + native build combined.

```kotlin
// Entry: Activity hosts Compose UI
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        setContent { AppUI() }
    }
}
```

## 5. React Native vs Jetpack Compose Comparison

| Layer | React Native | Android Compose project |
|-------|--------------|---------------------------|
| UI code | JS/TS (`.tsx`) | Kotlin (`.kt`) |
| Entry | `App.tsx` | `MainActivity.kt` |
| Dependencies | `package.json` | `app/build.gradle.kts` |
| App identity | bundle id in Gradle/Expo | `applicationId` + manifest |
| Dev server | Metro | None (direct install) |
| Assets | `assets/` / `require()` | `res/` + `assets/` |
| Config | `app.json`, env files | manifest + Gradle + `res/values` |
| iOS | `ios/` folder | N/A (Android-only project) |
| Bridge | JS ↔ Native modules | Direct Android/Kotlin APIs |

## 6. Code Practice Setup

Open your workbook Android project side-by-side with any RN project you have locally (or recall structure). Paste Section 7 into `MainActivity.kt`.

Package: `com.example.rncomposeworkbook` (yours may differ).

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
import com.example.rncomposeworkbook.ui.theme.RnComposeWorkbookTheme

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RnComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    ProjectCompareScreen(Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
private fun ProjectCompareScreen(modifier: Modifier = Modifier) {
    val rows = listOf(
        "RN App.tsx → MainActivity.kt + composables",
        "package.json → app/build.gradle.kts",
        "Metro → Gradle build + install",
        "android/ folder → entire project is android/"
    )
    Column(
        modifier = modifier.padding(24.dp).fillMaxSize(),
        verticalArrangement = Arrangement.spacedBy(10.dp)
    ) {
        Text("Android vs RN Project", style = MaterialTheme.typography.headlineMedium)
        rows.forEach { Text(it) }
    }
}
```

## 8. How to Run

Standard Gradle sync + Run ▶.

## 9. Expected Output

Four mapping lines on screen; confirms Compose UI runs from native-only project.

## 10. Practice Task

1. Open `app/build.gradle.kts`; find `applicationId`—add fifth `Text` showing it.
2. List one RN script (`npm start`) and its Gradle-ish equivalent (`Run ▶` / `./gradlew installDebug`) in Section 11 bullets.
3. Screenshot with `applicationId` visible.
4. Optional: note path to your RN `android/app/build.gradle` for comparison.

## 11. Practice Area

### My Practiced Code

```kotlin


```

### What I Changed

- 
- 
- 

## 12. Screenshot Proof

**Filename:** `02-android-project-basics-01-android-project-vs-react-native-project.png`

## 13. Common Mistakes

- **Searching for `package.json` in Compose project** — dependencies are Gradle coordinates.
- **Editing RN `android/` mental model only** — you now own the whole tree.
- **Expecting shared JS business logic** — rewrite logic in Kotlin or share via KMP later (out of scope).
- **Confusing workbook Markdown repo with Android project** — two separate roots.
- **Assuming Expo plugins apply** — native config is manifest + Gradle.

## 14. Summary

A Compose project is what RN keeps inside `android/`—plus your UI in Kotlin instead of JS. `MainActivity` + Gradle replace `App.tsx` + Metro; carry this map forward through manifest, resources, and build variant lessons.
