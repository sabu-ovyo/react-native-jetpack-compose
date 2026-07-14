# Logcat Basics

## 1. Goal

Use Android **Logcat** to read app logs, filter noise, and debug issues—the primary replacement for Metro terminal output and `console.log` when building Compose apps.

## 2. Why This Matters for React Native Developers

RN trains you to watch Metro’s terminal. Kotlin `Log.d`, exceptions, and system messages go to **Logcat**—a high-volume stream. Without filters you drown in noise; with tag/package filters you get the same focused signal as `console.log('[Auth]', user)`.

## 3. React Native Mental Model

```typescript
console.log('fetch started');
console.warn('deprecated API');
console.error('failed', error);
```

```bash
# Metro shows JS logs
# adb logcat for native when needed
```

Flipper / React Native DevTools for richer views.

## 4. Jetpack Compose Mental Model

```kotlin
Log.d("Auth", "fetch started")
Log.w("Auth", "deprecated API")
Log.e("Auth", "failed", exception)
```

Logcat levels: **Verbose, Debug, Info, Warn, Error** (V D I W E).

Studio: **Logcat** tool window → dropdowns for device, process, filter query:

```text
tag:Workbook
package:mine
level:warn
```

```text
regex filters and saved filters
```

## 5. React Native vs Jetpack Compose Comparison

| RN | Logcat |
|----|--------|
| `console.log` | `Log.d(tag, msg)` |
| `console.warn` | `Log.w` |
| `console.error` | `Log.e` (+ throwable) |
| Metro terminal | Logcat window |
| Red box error | crash stack in Logcat + Studio link |
| `__DEV__` logs | guard with `if (BuildConfig.DEBUG)` |
| JSON log objects | string templates / structured logging libs later |

## 6. Code Practice Setup

1. Open **Logcat** (bottom tool strip).
2. Select your app process after Run ▶.
3. Paste Section 7 with multiple log levels.

## 7. Copy-Paste Working Code

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import android.util.Log
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Button
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RnComposeWorkbookTheme

private const val TAG = "Workbook"

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        Log.i(TAG, "onCreate — Info level (like console.log)")
        enableEdgeToEdge()
        setContent {
            RnComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    LogcatBasicsScreen(Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
private fun LogcatBasicsScreen(modifier: Modifier = Modifier) {
    var status by remember { mutableStateOf("idle") }

    Column(
        modifier = modifier.padding(24.dp).fillMaxSize(),
        verticalArrangement = Arrangement.spacedBy(10.dp)
    ) {
        Text("Logcat Basics", style = MaterialTheme.typography.headlineMedium)
        Text("Status: $status")
        Text("Filter Logcat: tag:Workbook")
        Button(onClick = {
            status = "loading"
            Log.d(TAG, "Debug: fetch started")
            Log.w(TAG, "Warn: slow network simulated")
            status = "done"
            Log.i(TAG, "Info: fetch finished, status=$status")
        }) { Text("Emit logs") }
        Button(onClick = {
            try {
                error("Simulated failure")
            } catch (e: IllegalStateException) {
                Log.e(TAG, "Error: simulated crash avoided", e)
                status = "error"
            }
        }) { Text("Log error with stack") }
    }
}
```

## 8. How to Run

Run ▶ → Logcat filter `tag:Workbook` → tap **Emit logs** and **Log error with stack**.

## 9. Expected Output

**UI:** status transitions idle → loading → done, or error after second button.

**Logcat:**

- `I Workbook: onCreate...`
- `D Workbook: Debug: fetch started`
- `W Workbook: Warn: slow network...`
- `I Workbook: Info: fetch finished...`
- `E Workbook: Error: simulated...` with stack trace clickable in Studio

## 10. Practice Task

1. Create saved Logcat filter named `Workbook` with query `tag:Workbook`.
2. Change TAG to `RNComposeWB`; update filter; confirm logs still appear.
3. Add `Log.d` only when `BuildConfig.DEBUG` is true on button click.
4. Screenshot Logcat showing D/W/E lines (crop OK); Section 11 paste.

## 11. Practice Area

### My Practiced Code

```kotlin


```

### What I Changed

- 
- 
- 

## 12. Screenshot Proof

**Filename:** `02-android-project-basics-09-logcat-basics.png`

Prefer screenshot including Logcat panel with colored log levels visible.

## 13. Common Mistakes

- **No process selected** — Logcat empty or shows system only.
- **Wrong tag filter typo** — `Workbook` vs `workbook` (case-sensitive tag you define).
- **Logging huge strings in production** — wrap verbose logs in `BuildConfig.DEBUG`.
- **Using `println` only** — appears in Logcat stdout but harder to filter; prefer `Log`.
- **Ignoring E-level lines** — red Logcat entries often explain crashes RN devs miss without Metro red box.

## 14. Summary

Logcat is Metro + `console` for Kotlin Android. Use consistent **tags**, **level** discipline, and saved filters—start with `tag:Workbook` on every run until it is muscle memory.
