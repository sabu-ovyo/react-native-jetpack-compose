# How to Use This Workbook

## 1. Goal

Understand how this workbook is organized, what you need before you start, and how to complete each lesson so your React Native background becomes a real Jetpack Compose skill—not just reading material you never ran.

## 2. Why This Matters for React Native Developers

You already know how to ship mobile UI with React Native. This workbook does not ask you to forget that. It asks you to **translate** what you know: components → composables, Metro → Gradle, Expo config → AndroidManifest, `useState` → `remember`, and so on.

If you skip the workbook rhythm—read, run code, screenshot, practice—you will end up with notes but no muscle memory. Android Studio, Gradle sync, and Kotlin syntax feel foreign at first; the structured loop here is designed to make them feel familiar within a few weeks.

## 3. React Native Mental Model

In React Native you typically:

- Clone or create one app repo and keep building in it
- Learn from docs + Stack Overflow + copying snippets into `App.tsx`
- Verify with Fast Refresh and the Metro console
- Track progress informally (commits, branches, or nothing at all)

```tsx
// Typical RN learning loop
export default function App() {
  const [count, setCount] = useState(0);
  return (
    <View>
      <Text>Count: {count}</Text>
      <Button title="Add" onPress={() => setCount(c => c + 1)} />
    </View>
  );
}
```

You change code → save → see UI update. This workbook mirrors that loop on Android.

## 4. Jetpack Compose Mental Model

Here you will:

- Use **one local Compose project** for all lessons (created in `02-create-jetpack-compose-project.md`)
- Open Markdown lessons in this repo (or your editor) while Android Studio holds the runnable app
- Paste lesson code into `MainActivity.kt` (or files the lesson specifies)
- Run on emulator or device, capture a screenshot, then do the practice task in Section 11

```kotlin
// Same learning loop in Compose
@Composable
fun CounterScreen() {
    var count by remember { mutableStateOf(0) }
    Column {
        Text("Count: $count")
        Button(onClick = { count++ }) { Text("Add") }
    }
}
```

Each lesson file has the **same 14 sections**. Sections 7–11 are where you actually work.

## 5. React Native vs Jetpack Compose Comparison

| Topic | React Native | Jetpack Compose |
|-------|--------------|-----------------|
| Learning material | Docs, blog posts, video courses | This workbook + official Android docs |
| Runnable project | One RN/Expo app | One Android Studio Compose project |
| Entry file | `App.tsx` / `index.js` | `MainActivity.kt` |
| Hot reload | Fast Refresh (Metro) | Live Edit / Apply Changes (limited vs RN) |
| Verify UI | Simulator + terminal logs | Emulator/device + Logcat |
| Track progress | Git commits, optional | Git commits + **screenshots** in `98-practice-log/` |
| Package identity | `app.json` / bundle ID | `applicationId` in Gradle + package in Kotlin |

## 6. Code Practice Setup

1. Read lessons in order within each folder (`00` → `01` → …).
2. Keep this workbook repo open in Cursor or VS Code for Markdown.
3. Create your Compose practice project once (next lessons in `00-course-setup/`).
4. Suggested package name: `com.example.rncomposeworkbook` — **replace** with your own (e.g. `com.yourname.learncompose`) when Android Studio asks during project creation.
5. For every lesson with code, paste into that single project unless the lesson says otherwise.
6. After running, save screenshots using the naming pattern in Section 12.

You do **not** need a separate Android project per lesson.

## 7. Copy-Paste Working Code

Use this after you have any Empty Activity (Compose) project. It proves your workbook + IDE loop works. Replace the package line with yours.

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
                    Column(
                        modifier = Modifier
                            .padding(innerPadding)
                            .padding(24.dp)
                            .fillMaxSize(),
                        verticalArrangement = Arrangement.spacedBy(12.dp)
                    ) {
                        Text(
                            "Workbook Ready",
                            style = MaterialTheme.typography.headlineMedium
                        )
                        Text("Lesson: How to Use This Workbook")
                        Text("Next: Android Studio Setup → Create Project → Run")
                    }
                }
            }
        }
    }
}
```

> **Theme import:** Android Studio generates a theme composable from your project name (e.g. `RnComposeWorkbookTheme`). Use whatever name Studio created in `ui/theme/Theme.kt`.

## 8. How to Run

1. Open your Compose project in Android Studio.
2. Replace `MainActivity.kt` with the code above (fix package + theme import).
3. Wait for **Gradle sync** to finish (no errors in the Build tool window).
4. Select a device: **Device Manager** → create/start a virtual device, or plug in a phone with USB debugging.
5. Click the green **Run** ▶ button (or `Control + R` on Mac / `Shift + F10` on Windows).
6. Confirm the app opens and shows the three lines of text.

## 9. Expected Output

On the emulator or device you should see:

- A Material 3 styled screen (your theme colors)
- Title: **Workbook Ready**
- Subtitle lines mentioning this lesson and what to do next
- No crash dialog; app stays open

If you see a blank white screen or immediate crash, check package name, theme import, and that `minSdk` is at least 24 (Studio default for new Compose projects is usually fine).

## 10. Practice Task

1. Skim the table of contents in the repo `README.md` (do not edit it)—note the three phases: setup, Kotlin, project basics.
2. Create a folder on your machine for screenshots: e.g. `98-practice-log/screenshots/` inside this workbook repo or beside your Android project.
3. Change the third `Text` line in `MainActivity` to include **your name** and today's date.
4. Run again and take your first proof screenshot (Section 12).
5. In Section 11, paste your modified `MainActivity` and note what you changed.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt here after the practice task.


```

### What I Changed

- 
- 
- 

## 12. Screenshot Proof

Save a PNG of the running app showing your personalized third line.

**Filename:** `00-course-setup-00-how-to-use-this-workbook.png`

Store under `98-practice-log/screenshots/` (or your chosen practice folder). Consistent names make the completion checklist easy to audit later.

## 13. Common Mistakes

- **Opening only the workbook repo in Android Studio** — Markdown lessons live here; the **runnable** app is a separate Gradle project you create.
- **Creating a new Android project per lesson** — one project is enough; you overwrite or extend `MainActivity` per topic.
- **Skipping screenshots** — future-you will not remember which lessons you actually ran.
- **Wrong package in pasted code** — first line of `MainActivity.kt` must match your app’s package from `build.gradle.kts` (`applicationId`).
- **Theme import mismatch** — copy the theme composable name from `ui/theme/Theme.kt`, not from this workbook verbatim if your project name differs.

## 14. Summary

This workbook is a **hands-on translation guide**: same learning loop as React Native (edit → run → see UI), but with Android Studio, Kotlin, and Jetpack Compose. Use one Compose project for all exercises, follow every section through Practice and Screenshot Proof, and treat your React Native experience as the map—not the destination.
