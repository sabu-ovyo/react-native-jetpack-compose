# App Crash: Reading the Stack Trace

## 1. Goal

Intentionally trigger a recoverable crash scenario, read the **Logcat stack trace**, and locate the failing line—same skill as reading redbox stack traces in React Native.

## 2. Why This Matters for React Native Developers

RN redbox shows JS stack; Android crashes show Java/Kotlin stack in Logcat with `FATAL EXCEPTION`. Learning to scroll to *Caused by* and your package (`com.example.rncomposeworkbook`) finds bugs faster than guessing.

## 3. React Native Mental Model

```
ERROR  TypeError: Cannot read property 'x' of undefined
  at PostsScreen (PostsScreen.tsx:12)
```

## 4. Jetpack Compose Mental Model

```
FATAL EXCEPTION: main
java.lang.IllegalStateException: Demo crash — tap button caused this
    at com.example.rncomposeworkbook.MainActivityKt$CrashDemo$1$1.invoke(MainActivity.kt:42)
```

## 5. React Native vs Jetpack Compose Comparison

| RN | Android |
|----|---------|
| Redbox / Yellowbox | Logcat red `E AndroidRuntime` |
| JS file + line | `.kt` file + line |
| Fast Refresh survive | Process may die — app restarts |
| Hermes stack | JVM stack trace |

## 6. Code Practice Setup

Demo button throws `IllegalStateException` with clear message. **Do not ship crash code**—workbook learning only.

## 7. Copy-Paste Working Code

**`MainActivity.kt`:**

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import android.util.Log
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Button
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
                CrashReadingDemo()
            }
        }
    }
}

@Composable
fun CrashReadingDemo() {
    Column(Modifier.padding(24.dp)) {
        Text("Stack Trace Reading Demo")
        Text("Tap crash — read Logcat FATAL EXCEPTION")
        Button(onClick = {
            Log.d("CrashDemo", "About to throw — find this line before crash")
            throw IllegalStateException("Demo crash — read stack trace in Logcat")
        }) {
            Text("Trigger Crash")
        }
        Button(onClick = {
            Log.d("CrashDemo", "Safe path — no crash")
        }) {
            Text("Safe Button")
        }
    }
}
```

**How to read stack trace:**

1. Logcat level **Error**.
2. Find `FATAL EXCEPTION: main`.
3. Read exception message line.
4. Find first frame in `com.example.rncomposeworkbook`.
5. Open file at line number.

## 8. How to Run

Tap **Trigger Crash**—app dies. Read Logcat before process clears (enable **Pause on crash** in Logcat if needed).

## 9. Expected Output

```
IllegalStateException: Demo crash — read stack trace in Logcat
    at ...MainActivity.kt:XX
```

## 10. Practice Task

1. Cause NPE with `null!!` in practice copy—find `KotlinNullPointerException` line.
2. Wrap risky code in `runCatching` in ViewModel instead of crashing UI thread.
3. Map RN redbox screenshot habit to Logcat export for bug reports.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot Logcat FATAL EXCEPTION with workbook package frame visible.

Save as: `screenshots/12-debugging/09-stacktrace.png`

## 13. Common Mistakes

- **Reading only message, not stack** — line number is critical.
- **Ignoring caused-by chain** — root cause may be nested
- **Filtering Logcat too aggressively** — include `AndroidRuntime`
- **Leaving demo throw in production build** — remove after exercise

## 14. Summary

Android crashes speak Logcat, not redbox. Find `FATAL EXCEPTION`, read your package frames, fix the line. RN developers should practice exporting Logcat the way they screenshot Metro errors—essential for networking, permissions, and Compose bugs.
