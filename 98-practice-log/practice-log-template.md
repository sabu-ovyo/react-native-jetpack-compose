# Practice Log Template

## 1. Goal

Learn how to use this **practice log template** after every workbook lesson: capture what you built, what you changed, and proof that you ran the code—so your Compose learning stays as traceable as your React Native experiment notes.

## 2. Why This Matters for React Native Developers

You probably already jot down what broke when trying a new RN library. Jetpack Compose practice is the same habit: one log entry per topic prevents “I read it but never ran it” gaps. This file is the master template; copy it into your own notes or duplicate the structure in section 11 of each lesson.

## 3. React Native Mental Model

After trying `react-navigation` or Axios, you might note:

- Branch name / date
- Snippet that worked
- Screenshot of simulator
- “Still confused about params”

## 4. Jetpack Compose Mental Model

After each Compose lesson:

- Lesson file name (e.g. `06-suspend-functions-vs-async-await.md`)
- Kotlin files touched in `com.example.rncomposeworkbook`
- Logcat tag used
- Screenshot path under `screenshots/`
- Follow-up questions

## 5. React Native vs Jetpack Compose Comparison

| Field | RN habit | Compose workbook habit |
|-------|----------|--------------------------|
| Proof | Simulator screenshot | Emulator + Logcat screenshot |
| Code | Gist / branch | Paste in **My Practiced Code** |
| Run command | `npx react-native run-android` | Android Studio Run ▶ |
| Blockers | Metro red screen | Build output / Logcat |

## 6. Code Practice Setup

1. Create a folder on your machine: `workbook-practice-logs/` (outside this repo is fine).
2. After each lesson, open this template OR use section 11 in the lesson file.
3. Keep screenshots in `screenshots/<section>/` with consistent names.
4. Package for all code: `com.example.rncomposeworkbook`.

## 7. Copy-Paste Working Code

**Filled example log entry (copy this structure):**

```markdown
# Practice Log Entry

**Date:** 2026-07-14
**Lesson:** 09-networking-and-api/06-suspend-functions-vs-async-await.md
**Topic:** Suspend Functions vs async / await

## What I did
- Added PostsViewModel with viewModelScope.launch
- Wired PostsScreen with collectAsState
- Tapped Reload on emulator

## Files touched
- app/src/main/java/com/example/rncomposeworkbook/ui/posts/PostsViewModel.kt
- app/src/main/java/com/example/rncomposeworkbook/MainActivity.kt

## Logcat
- Tag: PostsViewModel
- Saw: "ViewModel created: 18394721"

## Result
- PASS — list showed 5 posts after spinner

## Still unclear
- When to use LaunchedEffect vs viewModelScope only

## Screenshot
- screenshots/09-networking/06-suspend-functions.png
```

**Minimal Kotlin logging demo (optional in your project):**

```kotlin
// Drop into any lesson MainActivity onCreate after practice
android.util.Log.i(
    "PracticeLog",
    "Lesson=06-suspend-functions result=success posts=5"
)
```

## 8. How to Run

1. Complete a lesson’s **Practice Task**.
2. Fill **My Practiced Code** and **What I Changed** in the lesson (or this template).
3. Save screenshot with lesson slug filename.
4. Optionally log one `PracticeLog` line to Logcat for searchability.

## 9. Expected Output

A completed log entry with date, lesson id, pass/fail, screenshot path, and one “still unclear” bullet—takes 5–10 minutes per topic.

## 10. Practice Task

1. Copy the filled example above into your personal `workbook-practice-logs/` and replace with your real first entry.
2. Log three lessons from section 09 using the same format.
3. Add a “time spent” field and track weekly totals.

## 11. Practice Area

### My Practiced Code

```markdown
# Practice Log Entry

**Date:** ___________
**Lesson:** ___________
**Topic:** ___________

## What I did
-

## Files touched
-

## Logcat
- Tag:
- Saw:

## Result
- [ ] PASS  [ ] FAIL — notes:

## Still unclear
-

## Screenshot
- screenshots/___/___
```

### What I Changed

- _Describe how you customized this template (extra fields, Notion, Obsidian, etc.)._

## 12. Screenshot Proof

Your proof for *this* meta-lesson: screenshot of one filled practice log entry (can be in Notes app or markdown editor) plus optional Logcat line `PracticeLog`.

Save as: `screenshots/98-practice-log/practice-log-template-example.png`

## 13. Common Mistakes

- **Skipping logs on “easy” lessons** — gaps compound by section 10.
- **Screenshots without lesson slug** — hard to find later; use naming guide lesson.
- **Pasting entire project** — log only *your* deltas in **My Practiced Code**.
- **No failure notes** — “FAIL + error message” helps more than only successes.

## 14. Summary

The practice log template turns workbook reading into accountable practice. Mirror your RN learning notes: date, lesson, code touched, screenshot, blockers. Reuse section 11 in every technical lesson or maintain a central log file with this structure.
