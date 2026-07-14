# Create a Jetpack Compose Project

## 1. Goal

Create **one** Empty Activity (Compose) project in Android Studio that becomes your lab for every workbook lesson. You will not scatter practice across multiple repos.

## 2. Why This Matters for React Native Developers

In RN you often run `npx create-expo-app` once and grow that codebase. Compose lessons assume the same: a stable `MainActivity`, Gradle module, and theme you revisit. Creating the wrong template (Views-only, no Compose) forces painful migration mid-course.

Your **applicationId** (package) is like RN’s bundle identifier—it must stay consistent when you paste lesson code.

## 3. React Native Mental Model

```bash
# Expo
npx create-expo-app MyApp
cd MyApp
npx expo start

# Bare RN
npx @react-native-community/cli init MyApp
```

You get `App.tsx`, `package.json`, `ios/`, `android/`. The `android/` folder is generated native code you rarely touch in RN; in Compose **you live in that native Android app** full time.

```tsx
// App.tsx — single entry you customize
export default function App() {
  return <View><Text>Hello</Text></View>;
}
```

## 4. Jetpack Compose Mental Model

```text
File → New → New Project
  → Phone and Tablet → Empty Activity (Compose)
  → Name: RnComposeWorkbook (or your choice)
  → Package: com.example.rncomposeworkbook
  → Language: Kotlin
  → Minimum SDK: API 24+ (Studio default OK)
```

Generated entry:

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MyAppTheme {
                // Greeting composable from template
            }
        }
    }
}
```

`setContent { }` is the Compose equivalent of rendering `<App />`.

## 5. React Native vs Jetpack Compose Comparison

| Step | React Native | Jetpack Compose |
|------|--------------|-----------------|
| Create app | CLI / Expo wizard | Android Studio New Project wizard |
| Project name | `package.json` name | Gradle `rootProject.name` |
| App id | `expo.android.package` / bundle id | `applicationId` in `app/build.gradle.kts` |
| Entry UI | `App.tsx` | `MainActivity.kt` + composables |
| UI toolkit choice | React Native (fixed) | Must pick **Compose** template |
| Dependency manager | npm/yarn | Gradle (Kotlin DSL) |
| Dev server | Metro | No separate server; install APK |

## 6. Code Practice Setup

### Wizard steps (do exactly this)

1. **Android Studio** → **New Project**.
2. Template: **Empty Activity** — confirm subtitle says **Jetpack Compose** (not legacy Empty Activity).
3. **Name:** `RnComposeWorkbook` (or personal preference).
4. **Package name:** `com.example.rncomposeworkbook` — change `example` to your domain-style id if you want (`com.sabuovyo.rnworkbook`).
5. **Save location:** pick a path **outside** this Markdown workbook repo (recommended: sibling folder like `~/Projects/RnComposeWorkbook`).
6. **Build configuration language:** Kotlin DSL (`build.gradle.kts`).
7. **Minimum SDK:** API 24 or higher.
8. Finish → wait for Gradle sync.

### After creation, verify these files exist

- `app/src/main/java/.../MainActivity.kt`
- `app/src/main/java/.../ui/theme/Theme.kt`
- `app/build.gradle.kts` with `compose` dependencies

Do **not** put this Gradle project inside the lesson Markdown folders.

## 7. Copy-Paste Working Code

Replace the template `MainActivity.kt` with this complete file (adjust `package` and `Theme` import to match Studio output):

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
                    WorkbookProjectCreatedScreen(
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@androidx.compose.runtime.Composable
private fun WorkbookProjectCreatedScreen(modifier: Modifier = Modifier) {
    Column(
        modifier = modifier
            .padding(24.dp)
            .fillMaxSize(),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        Text(
            "Compose Project Created",
            style = MaterialTheme.typography.headlineMedium
        )
        Text("Package: com.example.rncomposeworkbook")
        Text("Use this project for all workbook lessons")
    }
}
```

## 8. How to Run

1. Open the new project in Android Studio (if not already open).
2. Paste/replace `MainActivity.kt` as above; fix package and theme names.
3. **Build → Make Project** (`Cmd + F9` / `Ctrl + F9`).
4. Run on emulator or device ▶.

## 9. Expected Output

- Build succeeds without unresolved references.
- App title bar may show app name from `strings.xml` (e.g. RnComposeWorkbook).
- Body shows three lines: headline + package reminder + workbook instruction.
- Material 3 theme colors from default template.

## 10. Practice Task

1. Record your actual **package name** and **project path** in Section 11 notes.
2. Change the second `Text` to show **your real** `applicationId` from `app/build.gradle.kts`.
3. Add a fourth `Text` line: `Min SDK: <your minSdk>`.
4. Run and screenshot.
5. Bookmark this project in Android Studio **File → Open Recent** so you always return to the same lab.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your MainActivity.kt with your real package and minSdk line.


```

### What I Changed

- 
- 
- 

## 12. Screenshot Proof

**Filename:** `00-course-setup-02-create-jetpack-compose-project.png`

Show the app with your real package string and minSdk line visible.

## 13. Common Mistakes

- **Choosing non-Compose Empty Activity** — no `setContent`, no Material theme; start over with Compose template.
- **Creating project inside the workbook git repo** — mixes Markdown lessons with Gradle build artifacts; keep them separate.
- **Package mismatch in pasted code** — `package` line must match folder structure under `java/`.
- **Renaming app later without updating `applicationId`** — causes confusion when pasting future lessons; set package correctly once at creation.
- **Aborting during first Gradle sync** — let downloads finish; partial SDK breaks later lessons.

## 14. Summary

You now have the RN equivalent of “my one Expo app”: a single Compose project with `MainActivity` as entry. Every following lesson pastes into this codebase. Next: learn the folder layout so you know where manifest, Gradle, and Kotlin files live.
