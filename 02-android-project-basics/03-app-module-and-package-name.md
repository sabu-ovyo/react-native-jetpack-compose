# App Module and Package Name

## 1. Goal

Understand the `app` module, `namespace`, `applicationId`, and Kotlin `package` declaration—and keep them aligned when pasting workbook code.

## 2. Why This Matters for React Native Developers

RN uses bundle identifier (`com.company.app`) in Gradle and Expo config. Android adds **`namespace`** (R class, manifest merge) and **Kotlin package** (folder path). Mismatch causes red imports, wrong R class, and paste failures from this workbook.

## 3. React Native Mental Model

```gradle
// android/app/build.gradle
defaultConfig {
    applicationId "com.myapp.mobile"
}
```

```typescript
// app.json (Expo)
{ "expo": { "android": { "package": "com.myapp.mobile" } } }
```

Usually one id string; JS code does not declare package.

## 4. Jetpack Compose Mental Model

```kotlin
// app/build.gradle.kts
android {
    namespace = "com.example.rncomposeworkbook"
    defaultConfig {
        applicationId = "com.example.rncomposeworkbook"
    }
}

// MainActivity.kt — must match folder path
package com.example.rncomposeworkbook
```

- **`applicationId`** — unique on Play Store / device install (can differ per flavor).
- **`namespace`** — generated `R`, `BuildConfig` package (modern AGP).
- **`package` in .kt** — file location + imports.

Workbook suggests `com.example.rncomposeworkbook`; replace `example` with your domain.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Android Compose |
|---------|--------------|-----------------|
| Install id | `applicationId` | `applicationId` |
| Expo slug | `expo.android.package` | N/A |
| Code package | N/A (JS modules) | `package` line in each `.kt` |
| Namespace / R | implicit in RN android | `namespace` in Gradle |
| Module | `android/app` | `app/` module |
| Path sync | N/A | `java/com/example/.../File.kt` |

## 6. Code Practice Setup

Verify in Android Studio:

1. `app/build.gradle.kts` → `namespace` + `applicationId`
2. Folder path under `java/` matches package segments
3. First line of `MainActivity.kt` matches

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
                    PackageNameScreen(
                        applicationId = applicationContext.packageName,
                        kotlinPackage = this::class.java.`package`?.name ?: "unknown",
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@Composable
private fun PackageNameScreen(
    applicationId: String,
    kotlinPackage: String,
    modifier: Modifier = Modifier
) {
    Column(
        modifier = modifier.padding(24.dp).fillMaxSize(),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        Text("App Module & Package", style = MaterialTheme.typography.headlineMedium)
        Text("applicationId: $applicationId")
        Text("Kotlin package: $kotlinPackage")
        Text("Gradle namespace: check build.gradle.kts")
        Text("Module: app/")
    }
}
```

## 8. How to Run

Fix `package` + theme import → Run ▶.

## 9. Expected Output

`applicationId` and Kotlin package shown; typically identical for simple apps.

## 10. Practice Task

1. Confirm folder path: `app/src/main/java/<each/segment>/MainActivity.kt`.
2. If workbook package differs from yours, change only line 1 + imports—not Gradle ids unless intentional.
3. Add `Text("Theme import uses same package root")`.
4. Record your real `applicationId` in Section 11 bullets.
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

**Filename:** `02-android-project-basics-03-app-module-and-package-name.png`

## 13. Common Mistakes

- **Pasting `com.example.rncomposeworkbook` without changing** — compile error if your id differs.
- **File in wrong folder** — package declaration must match directory.
- **Confusing namespace with applicationId** — usually same in learning projects; flavors can diverge.
- **Renaming package only in Kotlin** — update Gradle + refactor in Studio.
- **Multiple applicationIds** — one `app` module = one default id for now.

## 14. Summary

Treat `applicationId` like RN bundle id; add Kotlin `package` + `namespace` as extra alignment rules. Before every workbook paste, match line 1 `package` to your project—Studio refactor is safer than manual moves.
