# How to Use Practice and Screenshots

## 1. Goal

Establish a repeatable practice habit: complete Section 10 tasks, paste your code in Section 11, capture named screenshots for proof, and track progress like you would with RN feature branches or learning journals—but adapted to this workbook’s structure.

## 2. Why This Matters for React Native Developers

RN devs often prove learning with GitHub commits or deployed Expo snippets. This course lives in **Markdown + one Android project + screenshots**. Without a system, lessons blur together and you cannot tell which Compose topics you actually executed versus only read.

Screenshots are your **visual test suite** until you build real portfolio apps.

## 3. React Native Mental Model

Common RN progress tracking:

```bash
git commit -m "feat: add counter screen"
# optional: screenshot for PR or portfolio
```

```tsx
// You might keep experiments in one App.tsx or under src/screens/Playground.tsx
```

Proof = running simulator + maybe TestFlight/Play internal track later.

## 4. Jetpack Compose Mental Model

Workbook loop per lesson:

```text
Read §1–6 → Paste §7 → Run §8 → Match §9 → Do §10
→ Paste in §11 → Screenshot §12 → Skim §13–14
```

Artifacts:

- **Code** lives in Android Studio project (not in Markdown repo `.kt` files).
- **Evidence** lives as PNGs with structured names in `98-practice-log/screenshots/`.
- **Reflection** in Section 11 (`What I Changed` bullets).

```kotlin
// Section 11 is for YOUR variant after the practice task
// Example: you renamed strings, added a Text line, tweaked colors
```

## 5. React Native vs Jetpack Compose Comparison

| Habit | React Native | This workbook |
|-------|--------------|---------------|
| Code home | `src/` in repo | `MainActivity.kt` + packages in Android project |
| Lesson format | Blog/docs | Fixed 14-section Markdown |
| Proof of work | Commits, screen recordings | Named PNG screenshots |
| Playground file | `App.tsx` experiments | Same Compose project, swap `MainActivity` |
| Checklist | Issues/Trello | `98-practice-log/topic-completion-checklist.md` |
| Naming | Freeform | `folder-lesson-slug.png` pattern |

## 6. Code Practice Setup

1. Create screenshot folder: `98-practice-log/screenshots/` in this workbook repo (or sync to cloud you use).
2. Keep Android project separate but linked in your notes (path + package).
3. After each lesson:
   - Save screenshot using Section 12 filename.
   - Optionally tick topic in `98-practice-log/topic-completion-checklist.md`.
4. Section 11: copy **your** final Kotlin from Android Studio into the Markdown fence (manual paste—good for diffing later).

**Package reminder:** `com.example.rncomposeworkbook` — use your real id in practiced code.

## 7. Copy-Paste Working Code

Practice tracker UI—shows lesson id and reminds you to screenshot:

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
import androidx.compose.material3.Card
import androidx.compose.material3.CardDefaults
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
                    PracticeWorkflowScreen(Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@androidx.compose.runtime.Composable
private fun PracticeWorkflowScreen(modifier: Modifier = Modifier) {
    Column(
        modifier = modifier.padding(24.dp).fillMaxSize(),
        verticalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        Text("Practice Workflow", style = MaterialTheme.typography.headlineMedium)
        Card(colors = CardDefaults.cardColors(containerColor = MaterialTheme.colorScheme.primaryContainer)) {
            Column(Modifier.padding(16.dp), verticalArrangement = Arrangement.spacedBy(6.dp)) {
                Text("1. Run Section 7 code")
                Text("2. Complete Section 10 task")
                Text("3. Paste code in §11 fences")
                Text("4. Screenshot → 98-practice-log/screenshots/")
            }
        }
        Text(
            "Screenshot name:",
            style = MaterialTheme.typography.titleMedium
        )
        Text("00-course-setup-05-how-to-use-practice-and-screenshots.png")
    }
}
```

## 8. How to Run

1. Paste into `MainActivity.kt`, sync, Run ▶.
2. Verify checklist card displays four steps and screenshot filename at bottom.
3. Take the screenshot **from the emulator** (or Studio device panel camera icon).

### Emulator screenshot tips

- Emulator toolbar: **⋯** → **Screenshot**, or `Cmd + S` / save from device frame.
- macOS: `Cmd + Shift + 4` crop emulator window if needed.

## 9. Expected Output

- Material 3 card with four numbered practice steps.
- Filename line exactly as lesson specifies (you will save using that name).
- Clean UI, no debug overlay unless you enable it.

## 10. Practice Task

1. Create `98-practice-log/screenshots/` if missing.
2. Save this lesson’s PNG with the correct filename.
3. Copy this lesson’s `MainActivity` into Section 11 **below** (first real use of practice area).
4. Under **What I Changed**, write three bullets—even if one is “used code unchanged to learn workflow”.
5. Open `98-practice-log/screenshot-naming-guide.md` and confirm pattern matches `00-course-setup-05-...`.
6. Pick **one** upcoming Kotlin lesson; write its intended screenshot name in your notes using same pattern (`01-kotlin-basics-...` style when you reach that folder).

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your MainActivity.kt here.


```

### What I Changed

- 
- 
- 

## 12. Screenshot Proof

**Filename:** `00-course-setup-05-how-to-use-practice-and-screenshots.png`

Must show the Practice Workflow card and screenshot filename line. Store in `98-practice-log/screenshots/`.

**Naming pattern for other lessons:**

```text
<folder-number>-<folder-name>-<lesson-file-number>-<short-topic>.png

Examples:
01-kotlin-basics-for-react-native-devs-02-val-var-vs-const-let.png
02-android-project-basics-04-mainactivity-explained.png
```

Use lowercase and hyphens; match the lesson file prefix when possible.

## 13. Common Mistakes

- **Screenshot of code editor only** — proof requires **running UI** unless lesson is purely CLI (these lessons are UI-based).
- **Random filenames** — you cannot grep your progress later (`IMG_4032.png` syndrome).
- **Skipping Section 11** — future lessons assume you tried modifying code yourself.
- **Committing screenshots to wrong repo** — workbook PNGs go with workbook; Android project stays separate.
- **Pasting lesson code without running** — Section 9 output is your acceptance test.
- **Editing Markdown lesson files in place of practicing** — do not replace §7 in repo with your code; use §11 only.

## 14. Summary

Treat Sections 10–12 as non-optional: task, paste, screenshot. RN developers already know iteration; this formalizes evidence. With `98-practice-log/` and consistent PNG names, you build a visual history of Compose topics—ready for folder `01-kotlin-basics` next.
