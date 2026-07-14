# Topic Completion Checklist

## 1. Goal

Track which workbook topics you have **read**, **run on emulator**, and **logged with screenshot**—a completion dashboard for sections 09–12 and practice habits, similar to a RN learning roadmap checklist.

## 2. Why This Matters for React Native Developers

Course READMEs are long; checklists prevent skipping networking or architecture before jumping to Room. Marking “run ✓” forces the same accountability as finishing a RN bootcamp module project.

## 3. React Native Mental Model

```
[ ] React Navigation stacks
[x] FlatList keys
[ ] Offline cache
```

## 4. Jetpack Compose Mental Model

```
[ ] Read  [ ] Ran  [ ] Screenshot  — 09-01 Networking Overview
[x] Read  [x] Ran  [x] Screenshot  — 09-02 Retrofit vs Axios
```

Three checkboxes per lesson: read, run, proof.

## 5. React Native vs Jetpack Compose Comparison

| Checkbox | RN meaning | Workbook meaning |
|----------|------------|------------------|
| Read | Watched/read tutorial | All 14 headings skimmed |
| Run | Simulator launch | Android Studio Run on `com.example.rncomposeworkbook` |
| Screenshot | PR / notes | Named PNG per naming guide |
| Section gate | Ship feature | All lessons in folder before next section |

## 6. Code Practice Setup

1. Copy checklist from section 7 into Notion, GitHub issue, or printed doc.
2. Do not mark **Ran** until Gradle build succeeds and emulator shows lesson output.
3. Complete section 09 before section 10 (dependencies stack).

## 7. Copy-Paste Working Code

**Full checklist for sections 09–12 (48 lessons subset = 44 + 4 practice meta):**

```markdown
# Workbook completion — RN → Compose

Package: com.example.rncomposeworkbook
Legend: [ ] Read  [ ] Ran  [ ] Screenshot

## 09 — Networking and API
- [ ][ ][ ] 01 Networking Overview vs fetch / Axios
- [ ][ ][ ] 02 Retrofit vs Axios Service
- [ ][ ][ ] 03 OkHttp Basics
- [ ][ ][ ] 04 Kotlinx Serialization or Moshi
- [ ][ ][ ] 05 API Model Data Class
- [ ][ ][ ] 06 Suspend Functions vs async / await
- [ ][ ][ ] 07 Repository Pattern
- [ ][ ][ ] 08 Loading, Success, Error UI State
- [ ][ ][ ] 09 Render API Data in LazyColumn
- [ ][ ][ ] 10 Basic POST Request
- [ ][ ][ ] 11 Error Handling Basics
- [ ][ ][ ] 12 API Service Clean Structure

## 10 — Architecture basics
- [ ][ ][ ] 01 Compose Architecture Overview
- [ ][ ][ ] 02 MVVM for React Native Developers
- [ ][ ][ ] 03 ViewModel vs Custom Hook
- [ ][ ][ ] 04 StateFlow vs useState / Context
- [ ][ ][ ] 05 Repository Pattern
- [ ][ ][ ] 06 Use Case Layer Basics
- [ ][ ][ ] 07 UI State Sealed Class
- [ ][ ][ ] 08 Dependency Injection Intro
- [ ][ ][ ] 09 Hilt Basics
- [ ][ ][ ] 10 Feature Folder Structure
- [ ][ ][ ] 11 Clean Architecture: Simple Version
- [ ][ ][ ] 12 Screen State / Event Pattern

## 11 — Storage and device features
- [ ][ ][ ] 01 SharedPreferences vs AsyncStorage
- [ ][ ][ ] 02 DataStore Basics
- [ ][ ][ ] 03 Room Database Basics
- [ ][ ][ ] 04 Permissions Basics
- [ ][ ][ ] 05 Camera and Gallery Introduction
- [ ][ ][ ] 06 Location Basics
- [ ][ ][ ] 07 Notifications Basics
- [ ][ ][ ] 08 File Storage Basics
- [ ][ ][ ] 09 Secure Storage Basics
- [ ][ ][ ] 10 Platform-Specific Thinking

## 12 — Debugging and common errors
- [ ][ ][ ] 01 Logcat vs console.log
- [ ][ ][ ] 02 Common Kotlin Errors
- [ ][ ][ ] 03 Common Compose Errors
- [ ][ ][ ] 04 Common Gradle Errors
- [ ][ ][ ] 05 Common Emulator Errors
- [ ][ ][ ] 06 Recomposition Debugging
- [ ][ ][ ] 07 Network Debugging
- [ ][ ][ ] 08 Preview Errors
- [ ][ ][ ] 09 App Crash: Reading the Stack Trace
- [ ][ ][ ] 10 Clean, Rebuild, and Cache Fixes

## 98 — Practice log (meta)
- [ ][ ][ ] Practice Log Template — filled one real entry
- [ ][ ][ ] Daily Learning Log Template — one day logged
- [ ][ ][ ] Screenshot Naming Guide — folder created + 3 renamed shots
- [ ][ ][ ] Topic Completion Checklist — this file in use
```

**Progress Kotlin stamp (optional):**

```kotlin
Log.i("Checklist", "section=09 completed=4/12")
```

## 8. How to Run

1. After each lesson, update three checkboxes.
2. Weekly: count `Ran` column per section.
3. Gate: start section 10 only when section 09 has ≥10/12 `Ran` (adjust to your pace).

## 9. Expected Output

Visible progress: e.g. “09 Networking: 12/12 Read, 10/12 Ran, 8/12 Screenshot” at end of month.

## 10. Practice Task

1. Mark today’s lessons honestly—no partial credit for read-only.
2. Add column “RN parallel reviewed” if you compared to old RN project.
3. Export checklist PDF for accountability partner.

## 11. Practice Area

### My Practiced Code

```markdown
# My live checklist snapshot — UPDATE WEEKLY

Last updated: ___________
Sections complete (all Ran): 09 ___ 10 ___ 11 ___ 12 ___
Weakest section: ___
Next lesson file: ___________
```

### What I Changed

- _Extra columns: date completed, confidence 1–5, mentor review._

## 12. Screenshot Proof

Screenshot checklist with at least five lessons marked `[x] Ran` and matching screenshot files visible in split view.

Save as: `screenshots/98-practice-log/topic-checklist-progress.png`

## 13. Common Mistakes

- **Checking Read only** — workbook requires emulator practice.
- **Batch screenshots at end** — re-run lessons if shots missing.
- **Skipping practice-log meta topics** — habits matter as much as Retrofit.
- **Parallel sections** — architecture without networking causes confusion; follow order.

## 14. Summary

Topic completion checklist = read, run, screenshot per lesson for sections 09–12 plus practice-log setup. RN developers get a roadmap dashboard; honesty on **Ran** separates tutorial tourism from Compose skill. Pair with daily log and screenshot naming guide for full loop.
