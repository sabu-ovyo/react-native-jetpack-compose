# Daily Learning Log Template

## 1. Goal

Use this **daily learning log** to plan and review one Compose study day—time boxed like a standup for your RN→Compose transition, separate from per-lesson practice logs.

## 2. Why This Matters for React Native Developers

RN tutorials are endless; without a daily cap you context-switch forever. A daily log answers: *What did I study? What shipped on emulator? What carries to tomorrow?*—same discipline useful when learning React Navigation or Expo.

## 3. React Native Mental Model

Informal habit:

- Morning: pick ticket / tutorial
- Evening: “shipped dark mode toggle”
- Blockers: “Metro port busy”

## 4. Jetpack Compose Mental Model

Structured day:

- **Plan:** 1–3 workbook files (e.g. `09-03`, `09-04`)
- **Do:** run app, Logcat, screenshot
- **Review:** pass/fail, energy level, tomorrow’s first file

## 5. React Native vs Jetpack Compose Comparison

| Daily log field | RN example | Compose example |
|-----------------|------------|-----------------|
| Environment | Metro, Node 20 | Android Studio, API 34 AVD |
| Build issue | `gradlew clean` | Invalidate caches |
| Win | FlatList works | LazyColumn + API works |
| Tomorrow | React Query | Repository pattern lesson |

## 6. Code Practice Setup

1. Block 45–90 minutes per study day.
2. Open daily template below in your notes app.
3. Link to per-lesson practice logs when a lesson completes.
4. Project: `com.example.rncomposeworkbook` only.

## 7. Copy-Paste Working Code

**Filled example day:**

```markdown
# Daily Learning Log — 2026-07-14

## Plan (before studying)
- [ ] 09-networking/03-okhttp-basics.md
- [ ] 09-networking/04-kotlinx-serialization-or-moshi.md
- Time budget: 75 min

## Session notes
| Time | Activity | Outcome |
|------|----------|---------|
| 0:00 | Read OkHttp lesson | Understood interceptors ≈ Axios |
| 0:25 | Pasted OkHttpConfig + MainActivity | Build OK |
| 0:45 | Logcat filter OkHttpDemo | Saw 200 on /posts/1 |
| 1:00 | Serialization users list | 10 users in LazyColumn |

## Shipped on emulator
- OkHttp header interceptor demo
- Users list from /users

## Blockers
- First Gradle sync slow (kapt) — waited 3 min

## RN comparison of the day
- Axios interceptors ≈ OkHttp Interceptor chain

## Tomorrow first step
- Open 09-05-api-model-data-class.md before email/check Slack
```

**Kotlin “day stamp” demo (optional):**

```kotlin
Log.i("DailyLog", "date=2026-07-14 lessons=03,04 status=complete")
```

## 8. How to Run

1. Morning: copy empty template from section 11, fill **Plan**.
2. Evening: fill **Session notes** and **Shipped on emulator**.
3. Weekly: scan seven daily logs for recurring blockers (Gradle, emulator network).

## 9. Expected Output

One markdown file per study day with plan checked off and at least one emulator “shipped” line—even if small.

## 10. Practice Task

1. Log today using the filled example as style guide.
2. Add a “mood/energy” field (1–5) and correlate with Gradle pain.
3. Pair daily log with topic checklist lesson (next file in folder).

## 11. Practice Area

### My Practiced Code

```markdown
# Daily Learning Log — YYYY-MM-DD

## Plan (before studying)
- [ ] lesson path: ___
- [ ] lesson path: ___
- Time budget: ___ min

## Session notes
| Time | Activity | Outcome |
|------|----------|---------|
| | | |

## Shipped on emulator
-

## Blockers
-

## RN comparison of the day
-

## Tomorrow first step
-
```

### What I Changed

- _Extra columns you added (week theme, mentor question, etc.)._

## 12. Screenshot Proof

Screenshot one completed daily log (plan + shipped section filled).

Save as: `screenshots/98-practice-log/daily-log-example.png`

## 13. Common Mistakes

- **Planning 8 lessons per day** — burnout; prefer 1–3 depth lessons.
- **No “shipped” line** — reading ≠ practice; require emulator proof.
- **Duplicate per-lesson logs** — daily log summarizes; lesson log details code.
- **Skipping blockers** — patterns (Gradle, network) repeat until logged.

## 14. Summary

Daily learning log = plan, time-box, ship, review. It complements per-lesson practice logs and keeps RN developers honest about runnable progress—not just markdown consumed.
