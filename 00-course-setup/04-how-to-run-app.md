# How to Run the App

## 1. Goal

Run your Compose app reliably on an emulator or physical device, understand the run configuration toolbar, and know what “success” looks like compared to `npx expo start` or `run-android`.

## 2. Why This Matters for React Native Developers

RN trains you to keep Metro running and refresh JS. Android runs a **compiled APK**: each meaningful change needs rebuild/reinstall (with some Apply Changes shortcuts). If you don’t know Run vs Build vs Sync, you think Compose is “broken” when it’s just waiting on Gradle.

## 3. React Native Mental Model

```bash
# Terminal-driven run
npx expo start
# press a for Android

npx react-native run-android
```

- Metro bundles JS on the fly.
- Fast Refresh updates UI quickly.
- Errors often appear in terminal **and** red box overlay.

```tsx
// Shake device → Reload is common workflow
```

## 4. Jetpack Compose Mental Model

```text
Toolbar: [app] [device dropdown] ▶ Run   🐞 Debug
```

Flow:

1. **Gradle sync** (project open / dependency change)
2. **Compile** Kotlin + resources
3. **Install** APK on device
4. **Launch** `MainActivity`

Logs → **Logcat** (not Metro console).

```kotlin
// Changing this requires rebuild (or limited Apply Changes)
setContent { MyScreen() }
```

**Apply Changes** (⚡ lightning): small UI tweaks sometimes without full reinstall—less generous than Fast Refresh; still learn full Run first.

## 5. React Native vs Jetpack Compose Comparison

| Action | React Native | Jetpack Compose |
|--------|--------------|-----------------|
| Start dev loop | `expo start` / Metro | Open Studio, Run ▶ |
| Pick device | Expo menu / `adb` | Toolbar device dropdown |
| See logs | Terminal / Expo dev tools | Logcat window |
| Quick UI update | Fast Refresh | Apply Changes / re-Run |
| Install artifact | JS bundle + native shell | APK/AAB compile |
| Typical first-run wait | npm install + Metro | Gradle download + build |
| Reload | `r` in Metro or shake | Re-run app or Apply Changes |

## 6. Code Practice Setup

1. Project open in Android Studio with successful Gradle sync.
2. One running **AVD** or USB device with debugging enabled.
3. Run configuration set to **app** (default).
4. Package: your workbook project (`com.example.rncomposeworkbook` or custom).

No extra dependencies for this lesson.

## 7. Copy-Paste Working Code

`MainActivity` that shows run timestamp—proves you launched a fresh build:

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Button
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RnComposeWorkbookTheme
import java.text.SimpleDateFormat
import java.util.Date
import java.util.Locale

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RnComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    RunAppDemoScreen(Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@androidx.compose.runtime.Composable
private fun RunAppDemoScreen(modifier: Modifier = Modifier) {
    var launchTime by remember {
        mutableStateOf(formatNow())
    }
    Column(modifier = modifier.padding(24.dp)) {
        Text("How to Run the App", style = MaterialTheme.typography.headlineMedium)
        Text("Launched at: $launchTime")
        Text("Tap button, then Run ▶ again to see time change")
        Button(onClick = { launchTime = formatNow() }) {
            Text("Update time (in-session)")
        }
    }
}

private fun formatNow(): String =
    SimpleDateFormat("HH:mm:ss", Locale.getDefault()).format(Date())
```

## 8. How to Run

### Emulator

1. **Tools → Device Manager** → start your AVD (▶ on device row).
2. Toolbar device dropdown → select that emulator.
3. Click green **Run** ▶ (or `Control + R` Mac / `Shift + F10` Windows/Linux).
4. Watch **Build** tab → then app appears on emulator.

### Physical device

1. Enable **USB debugging** on phone.
2. Accept RSA fingerprint dialog on device.
3. Select phone in device dropdown → Run ▶.

### If Run is disabled

- Gradle sync failed → fix errors in **Build** window.
- No device → create/start AVD or connect phone.
- Wrong run config → choose **app** module.

### View logs

**View → Tool Windows → Logcat** → filter by package name.

## 9. Expected Output

- Build: `BUILD SUCCESSFUL`.
- Emulator/device opens your app full screen.
- Shows headline, **Launched at: HH:mm:ss**, instruction line, and button.
- Button updates time **without** rebuild; full re-Run updates `onCreate` launch time.

## 10. Practice Task

1. Run once; note launch time in screenshot.
2. Stop app (square Stop button in Studio), Run again—confirm time changes.
3. Open Logcat; filter `package:mine` or your applicationId; find line containing `Activity` start.
4. Try **Run → Apply Changes** after changing headline text—note whether it works without full restart (device/API dependent).
5. Record in Section 11 one difference you felt vs Expo/Metro workflow.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your MainActivity if you changed headline or added a log-related Text line.


```

### What I Changed

- 
- 
- 

## 12. Screenshot Proof

**Filename:** `00-course-setup-04-how-to-run-app.png`

Capture emulator with visible launch time and app UI (Run succeeded).

## 13. Common Mistakes

- **No device selected** — Studio builds nowhere useful; pick emulator first.
- **Expecting instant refresh like Metro** — full Kotlin changes need rebuild; patience on first builds.
- **Ignoring Gradle errors** — Run grayed out until sync passes.
- **Multiple emulators hogging RAM** — close unused AVDs.
- **Looking at terminal instead of Logcat** — `println` and crashes surface in Logcat.
- **USB cable charge-only** — device not visible to `adb`; use data-capable cable/port.

## 14. Summary

Running Compose is **compile → install → launch**, not Metro serve. Master the toolbar Run flow, Logcat for output, and expect rebuilds. The button vs re-Run exercise mirrors the difference between in-memory JS state and native activity lifecycle.
