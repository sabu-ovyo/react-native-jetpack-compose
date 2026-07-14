# Project Folder Structure

## 1. Goal

Navigate your Android Studio project tree confidently: know which folders map to React Native concepts (`android/`, `src/`, assets, config) so you open the right file when a lesson mentions Gradle, manifest, or `MainActivity`.

## 2. Why This Matters for React Native Developers

RN hides much of `android/` behind Expo or infrequent native edits. In Compose you edit **Kotlin, Gradle, and XML resources daily**. Confusing `app/` vs project root, or `res/` vs `java/`, wastes time when copy-pasting workbook code or fixing build errors.

## 3. React Native Mental Model

Typical RN repo (Expo or bare):

```text
my-rn-app/
├── App.tsx                 # UI entry
├── package.json            # deps + scripts
├── app.json / app.config   # app metadata
├── src/                    # optional app code
├── android/                # native Android (Gradle)
│   ├── app/src/main/
│   │   ├── AndroidManifest.xml
│   │   ├── java/.../MainActivity.kt
│   │   └── res/
│   └── build.gradle
└── ios/
```

You live in JS/TS; `android/` is backup terrain unless you eject or add native modules.

```tsx
// You think in src/components, not android/app/src/main/res
import { HomeScreen } from './src/screens/HomeScreen';
```

## 4. Jetpack Compose Mental Model

Compose-first project (what you created):

```text
RnComposeWorkbook/
├── app/                          # application module (your app)
│   ├── build.gradle.kts          # module deps, SDK, applicationId
│   └── src/main/
│       ├── AndroidManifest.xml   # app registration, permissions
│       ├── java/com/example/.../
│       │   ├── MainActivity.kt
│       │   └── ui/theme/
│       └── res/
│           ├── values/strings.xml
│           └── drawable/, mipmap/
├── build.gradle.kts              # project-level plugins
├── settings.gradle.kts           # module list
└── gradle/
```

**Rule of thumb:** Kotlin composables live under `java/` (or `kotlin/`); images/strings under `res/`; build identity in `app/build.gradle.kts`.

## 5. React Native vs Jetpack Compose Comparison

| RN location | Purpose | Compose equivalent |
|-------------|---------|-------------------|
| `App.tsx` | UI root | `MainActivity.kt` + root `@Composable` |
| `package.json` | npm deps | `app/build.gradle.kts` dependencies block |
| `app.json` | name, slug, icons | `AndroidManifest.xml` + `res/values/strings.xml` + mipmap |
| `src/` | feature code | `java/.../` packages (you create feature folders) |
| `android/build.gradle` | project Gradle | root `build.gradle.kts` |
| `android/app/build.gradle` | app module | `app/build.gradle.kts` |
| `assets/` | bundled files | `assets/` under `src/main/` (less common early) |
| Metro config | bundler | Gradle + Compose compiler (no JS bundle) |

## 6. Code Practice Setup

1. Open your **RnComposeWorkbook** (or named) project in Android Studio.
2. Switch to **Project** view (dropdown: Android → **Project**).
3. Expand: `app → src → main`.
4. Locate `MainActivity.kt`, `AndroidManifest.xml`, `res/values/strings.xml`, `app/build.gradle.kts`.
5. Optional: create package folder `ui/workbook` for future lesson composables—mirrors `src/components` in RN.

Suggested package base: `com.example.rncomposeworkbook` (replace with yours).

## 7. Copy-Paste Working Code

This `MainActivity` displays key paths as UI text—your “folder map” on screen:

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
                    FolderStructureScreen(Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
private fun FolderStructureScreen(modifier: Modifier = Modifier) {
    val paths = listOf(
        "MainActivity.kt → app/src/main/java/.../",
        "AndroidManifest.xml → app/src/main/",
        "strings.xml → app/src/main/res/values/",
        "Gradle deps → app/build.gradle.kts",
        "Theme → ui/theme/Theme.kt"
    )
    Column(
        modifier = modifier.padding(24.dp).fillMaxSize(),
        verticalArrangement = Arrangement.spacedBy(10.dp)
    ) {
        Text("Project Folder Map", style = MaterialTheme.typography.headlineMedium)
        paths.forEach { path ->
            Text(path, style = MaterialTheme.typography.bodyLarge)
        }
    }
}
```

## 8. How to Run

1. Replace `MainActivity.kt` with the code above (fix package/theme).
2. Sync Gradle if prompted.
3. Run ▶ on emulator or device.

## 9. Expected Output

A scroll-free or lightly scrollable list titled **Project Folder Map** with five path hints. Confirms you are editing the correct module (`app`) and that Compose renders from `MainActivity`.

## 10. Practice Task

1. In Android Studio Project view, click each file listed on screen and confirm it opens.
2. Find `applicationId` in `app/build.gradle.kts`; add a sixth `Text` line in the composable showing `applicationId = ...`.
3. Create folder `app/src/main/java/<yourpackage>/ui/workbook/` (empty is fine).
4. Re-run and screenshot.
5. Document in Section 11 which RN folder each Android path felt closest to.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste MainActivity with your applicationId line added.


```

### What I Changed

- 
- 
- 

## 12. Screenshot Proof

**Filename:** `00-course-setup-03-project-folder-structure.png`

Include the on-screen path list and your `applicationId` line.

## 13. Common Mistakes

- **Staying in Android view only** — harder to see full tree; switch to **Project** view when learning layout.
- **Editing wrong module** — single-module apps have one `app/`; don’t create duplicate source roots.
- **Putting Kotlin in `res/`** — `res/` is XML/drawables; Kotlin belongs under `java/` or `kotlin/`.
- **Looking for `App.tsx`** — entry is `MainActivity.kt`; accept the mental shift early.
- **Confusing project `build.gradle.kts` with `app/build.gradle.kts`** — dependencies for Compose go in **app** module file.

## 14. Summary

Your Compose app is the RN `android/app` module **without** a JavaScript layer on top. `MainActivity` + `app/build.gradle.kts` + `AndroidManifest.xml` + `res/` are the four pillars to memorize; this lesson’s UI map ties names to paths so future topics feel familiar.
