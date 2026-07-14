# Clean, Rebuild, and Cache Fixes

## 1. Goal

Apply the Android Studio **clean / rebuild / invalidate caches** workflow when builds act stale—Gradle, kapt, or IDE index issues—analogous to `watchman`, `npm start --reset-cache`, and `cd android && ./gradlew clean` in React Native.

## 2. Why This Matters for React Native Developers

You already know “turn it off and on again” for Metro. Native Android adds Gradle caches, kapt generated sources, and IDE indexes. Knowing the order: **Sync → Clean → Rebuild → Invalidate Caches** fixes mysterious “it worked yesterday” failures.

## 3. React Native Mental Model

```bash
rm -rf node_modules && npm install
npx react-native start --reset-cache
cd android && ./gradlew clean
```

## 4. Jetpack Compose Mental Model

```
Build → Clean Project
Build → Rebuild Project
File → Invalidate Caches → Invalidate and Restart
Delete app/build, .gradle (last resort)
```

## 5. React Native vs Jetpack Compose Comparison

| RN fix | Compose / Android fix |
|--------|----------------------|
| Metro cache reset | Invalidate Caches |
| `gradlew clean` | Clean Project |
| Reinstall node_modules | Re-sync Gradle / delete `.gradle` |
| Kill Metro | Stop Gradle daemons (Studio) |

## 6. Code Practice Setup

1. Open your one local Compose project in Android Studio.
2. Open `app/src/main/java/.../MainActivity.kt` and **replace the entire file** with the code in section 7.
3. Replace `package com.example.rncomposeworkbook` with your real package if different.
4. No extra dependencies required.
5. Use this screen as a “proof app still runs” check after Clean / Rebuild / Invalidate Caches.
6. Run with the Android Studio **Run** button.

**When to use each step:**

| Symptom | Try first |
|---------|-----------|
| Gradle sync weird | File → Sync Project with Gradle Files |
| Compile references old code | Build → Clean Project → Rebuild |
| IDE red but CLI builds | Invalidate Caches and Restart |
| Hilt/Room not generating | Clean + Rebuild (kapt) |
| Duplicate class after dep change | Clean + check dependency tree |

## 7. Copy-Paste Working Code

**File:** `app/src/main/java/.../MainActivity.kt` (full replacement)

```kotlin
package com.example.rncomposeworkbook

import android.os.Build
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                CleanRebuildDemo()
            }
        }
    }
}

@Composable
fun CleanRebuildDemo() {
    Column(Modifier.padding(24.dp)) {
        Text("Clean / Rebuild / Cache Fixes")
        Text("After clean rebuild, this screen proves app runs.")
        Text("Device: ${Build.MANUFACTURER} ${Build.MODEL}")
        Text("API: ${Build.VERSION.SDK_INT}")
        Text("Package: com.example.rncomposeworkbook")
    }
}
```

## 8. How to Run

1. **Build → Clean Project**
2. **Build → Rebuild Project**
3. Run app—verify demo screen.
4. If IDE still broken: **File → Invalidate Caches → Invalidate and Restart**

## 9. Expected Output

Fresh install runs demo screen. Build output shows full recompilation after clean.

## 10. Practice Task

1. Document personal checklist: Sync → Clean → Rebuild → Invalidate.
2. After adding Hilt, note kapt generated files under `build/generated`.
3. Compare RN “clean script” to Android Studio menu paths.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot successful Rebuild output or app running post-invalidate.

Save as: `screenshots/12-debugging/10-clean-rebuild.png`

## 13. Common Mistakes

- **Deleting `.gradle` first for every typo** — overkill; try clean first.
- **Invalidate on every run** — slow; use when IDE desynced.
- **Not uninstalling app after manifest merge weirdness** — manual uninstall helps.
- **Mixing RN android folder habits** — pure Compose project paths differ

## 14. Summary

Stale Android builds fix with Gradle clean/rebuild and IDE cache invalidation—RN’s `gradlew clean` + Metro reset combined. Use systematically before chasing phantom code bugs. kapt/Hilt/Room especially need rebuild after annotation changes.
