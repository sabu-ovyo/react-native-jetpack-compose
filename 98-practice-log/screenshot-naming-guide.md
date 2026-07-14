# Screenshot Naming Guide

## 1. Goal

Name and organize workbook screenshots consistently so proof is easy to find when revisiting topics—like naming RN simulator shots `login-error-ios.png` instead of `IMG_8842.png`.

## 2. Why This Matters for React Native Developers

Messy screenshots become useless for portfolios and recall. A fixed pattern (`section-lesson-slug.png`) mirrors good RN repo hygiene (`docs/screenshots/`).

## 3. React Native Mental Model

```
docs/
  screenshots/
    auth-login-success.png
    flatlist-pull-refresh.gif
```

## 4. Jetpack Compose Mental Model

```
screenshots/
  09-networking/
    06-suspend-functions.png
  10-architecture/
    09-hilt-basics.png
  12-debugging/
    01-logcat.png
  98-practice-log/
    practice-log-template-example.png
```

## 5. React Native vs Jetpack Compose Comparison

| Element | RN naming | Workbook naming |
|---------|-----------|-----------------|
| Folder | feature name | section number `09-networking` |
| File | kebab-case | `NN-slug-from-filename.md` |
| Proof | Simulator | Emulator + Logcat optional |
| Device | optional in name | add `-api34` if multiple AVDs |

## 6. Code Practice Setup

1. Create `screenshots/` at workbook root or inside your Android project notes.
2. Match folder numbers to README sections 09–12, 98.
3. Capture **emulator UI**; include **Logcat** for debugging/network lessons when lesson asks.

## 7. Copy-Paste Working Code

**Naming formula:**

```
screenshots/<section-folder>/<lesson-number>-<short-slug>.png
```

**Examples table:**

| Lesson file | Screenshot path |
|-------------|-----------------|
| `09-networking-and-api/01-networking-overview-vs-fetch-axios.md` | `screenshots/09-networking/01-networking-overview.png` |
| `10-architecture-basics/09-hilt-basics.md` | `screenshots/10-architecture/09-hilt-basics.png` |
| `12-debugging-and-common-errors/01-logcat-vs-console-log.md` | `screenshots/12-debugging/01-logcat.png` |
| `98-practice-log/practice-log-template.md` | `screenshots/98-practice-log/practice-log-template-example.png` |

**Logcat + emulator combo (debugging lessons):**

- One image with split: top = app, bottom = Logcat filtered by lesson tag.
- Slug suffix optional: `01-logcat-split.png`

**Kotlin reminder log when saving screenshot:**

```kotlin
Log.i("Screenshot", "saved=screenshots/09-networking/02-retrofit-vs-axios.png")
```

## 8. How to Run

1. Finish lesson practice task.
2. Take screenshot (macOS: Cmd+S in emulator, or Studio camera icon).
3. Rename immediately—do not leave Desktop clutter.
4. Reference path in practice log **Screenshot** field.

## 9. Expected Output

Every completed lesson links to a predictably named PNG under the right section folder.

## 10. Practice Task

1. Rename any old ambiguous screenshots using the table formula.
2. Create missing folders `09-networking` through `98-practice-log`.
3. Add `README.txt` inside `screenshots/` with one-line naming rule (local only—not repo README.md).

## 11. Practice Area

### My Practiced Code

```markdown
## My screenshot index (example)

| Date | Path | Lesson |
|------|------|--------|
| 2026-07-14 | screenshots/09-networking/01-networking-overview.png | 09-01 |
| 2026-07-14 | screenshots/12-debugging/01-logcat.png | 12-01 |

## Slugs I use for ambiguous lessons
- error-handling → `11-error-handling.png`
- state-event → `12-state-event-pattern.png`
```

### What I Changed

- _Custom suffixes or tools (CleanShot, Flameshot) you use._

## 12. Screenshot Proof

Meta-proof: screenshot of your `screenshots/` folder in Finder or IDE showing renamed files.

Save as: `screenshots/98-practice-log/screenshot-naming-proof.png`

## 13. Common Mistakes

- **Generic names `Screen Shot 2026...`** — rename on capture.
- **Wrong section folder** — breaks README learning order review.
- **Only IDE, no emulator** — practice proof usually needs UI run.
- **Huge PNGs** — crop to relevant UI/Logcat; keep under ~2MB for notes.

## 14. Summary

Screenshot naming = `screenshots/<section>/<NN>-<slug>.png`. Same discipline as documenting RN features. Tie each file to a lesson path and practice log row so future-you can audit Compose progress visually.
