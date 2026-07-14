# Logcat vs console.log

## 1. Goal

Use **Logcat** for structured Android logging from `MainActivity`—the direct equivalent of `console.log` in Metro—and learn log levels, tags, and filtering.

## 2. Why This Matters for React Native Developers

Metro prints `console.log` to the terminal; Android prints to **Logcat** in Android Studio with levels (`Log.d`, `Log.e`) and tags. Networking (OkHttp), crashes, and Compose debugging all flow here—not to a single JS console.

## 3. React Native Mental Model

```javascript
console.log('User loaded', user);
console.warn('Deprecated API');
console.error('Failed', error);
```

## 4. Jetpack Compose Mental Model

```kotlin
Log.d("WorkbookDemo", "User loaded: $user")
Log.w("WorkbookDemo", "Deprecated path")
Log.e("WorkbookDemo", "Failed", throwable)
```

Filter Logcat by tag `WorkbookDemo` or package `com.example.rncomposeworkbook`.

## 5. React Native vs Jetpack Compose Comparison

| RN | Android Logcat |
|----|----------------|
| `console.log` | `Log.d` (debug) |
| `console.warn` | `Log.w` |
| `console.error` | `Log.e` |
| Metro terminal | Android Studio Logcat window |
| Object inspect | String templates / structured logging |

## 6. Code Practice Setup

No dependencies. Demo buttons trigger different log levels from `MainActivity`.

## 7. Copy-Paste Working Code

**`MainActivity.kt`:**

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import android.util.Log
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Button
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

private const val TAG = "WorkbookLogcat"

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        Log.i(TAG, "MainActivity onCreate — like console.log on mount")
        setContent {
            MaterialTheme {
                LogcatDemo()
            }
        }
    }
}

@Composable
fun LogcatDemo() {
    Column(Modifier.fillMaxSize().padding(24.dp)) {
        Text("Logcat vs console.log")
        Text("Filter Logcat tag: $TAG")
        Button(onClick = { Log.d(TAG, "Debug: button tapped") }) { Text("Log.d Debug") }
        Button(onClick = { Log.i(TAG, "Info: user action") }) { Text("Log.i Info") }
        Button(onClick = { Log.w(TAG, "Warn: something odd") }) { Text("Log.w Warn") }
        Button(onClick = {
            Log.e(TAG, "Error: simulated failure", IllegalStateException("demo"))
        }) { Text("Log.e Error + stack") }
    }
}
```

## 8. How to Run

1. Run app on emulator.
2. Open **View → Tool Windows → Logcat**.
3. Set filter to `tag:WorkbookLogcat` or package name.
4. Tap each button and observe colors/levels.

## 9. Expected Output

| Button | Logcat level | Sample message |
|--------|--------------|----------------|
| onCreate | Info | `MainActivity onCreate...` |
| Debug | Debug | `Debug: button tapped` |
| Error | Error | Message + stack trace |

## 10. Practice Task

1. Add `Log.d` in a `LaunchedEffect` to see recomposition vs one-shot logs.
2. Compare OkHttp `HttpLoggingInterceptor` output in same Logcat window.
3. Remove or gate debug logs before release builds (conceptual ProGuard/R8).

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot Logcat filtered to `WorkbookLogcat` with multiple log levels visible.

Save as: `screenshots/12-debugging/01-logcat.png`

## 13. Common Mistakes

- **Logging on every recomposition without `LaunchedEffect`** — spam Logcat.
- **No tag** — cannot filter; use constant `TAG` per class.
- **Logging secrets** — tokens, passwords never in Logcat.
- **Looking at wrong process** — select your app process in Logcat dropdown.

## 14. Summary

Logcat is Android’s console: use `Log` with tags and levels, filter in Android Studio. Replace mental model of Metro `console.log` with tagged `Log.d/i/w/e`. Every debugging lesson in this section builds on Logcat literacy.
