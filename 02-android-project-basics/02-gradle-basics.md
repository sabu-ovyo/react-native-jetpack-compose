# Gradle Basics

## 1. Goal

Read `build.gradle.kts` files at project and app level, understand plugins, `dependencies`, SDK versions, and sync—Gradle is your npm + native build scripts combined.

## 2. Why This Matters for React Native Developers

RN touches `android/build.gradle` occasionally for SDK versions or signing. In Compose you add Compose libraries, bump `compileSdk`, and fix sync errors **often**. Fear of Gradle blocks progress; this lesson demystifies the two files you will open most.

## 3. React Native Mental Model

```json
// package.json
{
  "dependencies": {
    "react-native": "0.76.x",
    "axios": "^1.6.0"
  },
  "scripts": {
    "android": "react-native run-android"
  }
}
```

```gradle
// android/build.gradle — project ext, repos
// android/app/build.gradle — applicationId, dependencies
```

npm installs to `node_modules`; Gradle resolves Maven artifacts.

## 4. Jetpack Compose Mental Model

**Project** `build.gradle.kts` — plugin versions, shared repos.

**App** `app/build.gradle.kts` — Android config + dependencies:

```kotlin
android {
    namespace = "com.example.rncomposeworkbook"
    compileSdk = 35
    defaultConfig {
        applicationId = "com.example.rncomposeworkbook"
        minSdk = 24
        targetSdk = 35
    }
    buildFeatures { compose = true }
}

dependencies {
    implementation(platform("androidx.compose:compose-bom:2024.xx.xx"))
    implementation("androidx.compose.material3:material3")
}
```

**Sync** = read Gradle files + download deps (like `npm install` + codegen).

## 5. React Native vs Jetpack Compose Comparison

| Task | React Native | Gradle (Compose) |
|------|--------------|------------------|
| Add library | `npm install pkg` | `implementation("group:artifact:ver")` + sync |
| Lock versions | `package-lock.json` | Gradle lockfile (optional) + BOM |
| Run build | `run-android` | Run ▶ / `./gradlew assembleDebug` |
| SDK version | `compileSdkVersion` in app gradle | `compileSdk` in `app/build.gradle.kts` |
| App id | `applicationId` | same name in `defaultConfig` |
| Config language | Groovy common in RN | Kotlin DSL `.kts` in new projects |
| Dev bundler | Metro | none |

## 6. Code Practice Setup

1. Open `app/build.gradle.kts` in Android Studio.
2. Note `compileSdk`, `minSdk`, `applicationId`, Compose BOM line.
3. Paste Section 7 `MainActivity` (displays values you read manually in practice task).

## 7. Copy-Paste Working Code

```kotlin
package com.example.rncomposeworkbook

import android.os.Build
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
                    GradleBasicsScreen(
                        applicationId = applicationContext.packageName,
                        deviceSdk = Build.VERSION.SDK_INT,
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@Composable
private fun GradleBasicsScreen(
    applicationId: String,
    deviceSdk: Int,
    modifier: Modifier = Modifier
) {
    Column(
        modifier = modifier.padding(24.dp).fillMaxSize(),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        Text("Gradle Basics", style = MaterialTheme.typography.headlineMedium)
        Text("applicationId (from Gradle): $applicationId")
        Text("Device API level: $deviceSdk")
        Text("Check app/build.gradle.kts for compileSdk + minSdk")
        Text("Sync = npm install + native config reload")
    }
}
```

## 8. How to Run

Sync project (elephant icon) → Run ▶.

## 9. Expected Output

Shows runtime `applicationId` and device API; reminder lines about Gradle file.

## 10. Practice Task

1. In `app/build.gradle.kts`, read `minSdk` and `compileSdk`; add two `Text` lines with those values (hardcode numbers you read—Gradle constants are not readable from app code without BuildConfig tricks).
2. Trigger **Sync** after adding a comment line in Gradle (harmless `// workbook note`); confirm sync succeeds.
3. Find Compose BOM version in dependencies; note in Section 11.
4. Screenshot UI with SDK lines.

## 11. Practice Area

### My Practiced Code

```kotlin


```

### What I Changed

- 
- 
- 

## 12. Screenshot Proof

**Filename:** `02-android-project-basics-02-gradle-basics.png`

## 13. Common Mistakes

- **Editing wrong `build.gradle.kts`** — app deps go in **app** module.
- **Forgetting sync after dependency add** — unresolved imports until sync.
- **Version mismatch without BOM** — prefer Compose BOM for aligned versions.
- **Copying Groovy syntax into `.kts`** — `implementation` blocks differ slightly.
- **Changing `compileSdk` below library requirements** — follow Studio suggestions.

## 14. Summary

Gradle is how Compose projects manage dependencies and Android SDK levels—closer to `package.json` + RN android gradle than to Metro. Learn `app/build.gradle.kts` by heart; sync after every dependency change.
