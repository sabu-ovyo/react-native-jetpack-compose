# Emulator and Device Debugging

## 1. Goal

Run and debug on Android Emulator (AVD) and physical devices—ADB basics, device selection, USB debugging, and how this compares to iOS Simulator + Android emulator workflow in React Native.

## 2. Why This Matters for React Native Developers

You already used simulators for RN. Android Studio adds **Device Manager**, **ADB**, multiple API images, and hardware profile choices. Compose debugging attaches to the same devices; Logcat replaces Metro `console.log` for native/Kotlin output. Reliable device setup avoids half your “app won’t run” issues.

## 3. React Native Mental Model

```bash
# List devices
adb devices

npx react-native run-android --deviceId emulator-5554
```

Expo Go on physical device; shake menu → debug. RN debugger / Flipper historically for logs.

```typescript
console.log('user', user);
```

## 4. Jetpack Compose Mental Model

```text
Tools → Device Manager → Virtual Device → Cold Boot
Toolbar dropdown → select device → Run ▶ or Debug 🐞
```

```kotlin
Log.d("Workbook", "count=$count")  // Logcat tag
```

- **ADB** — Android Debug Bridge (`adb devices`, install, log)
- **Debug build** — breakpoints in Kotlin, Evaluate Expression
- **Wireless debugging** — Android 11+ pairing (optional)

## 5. React Native vs Jetpack Compose Comparison

| Task | React Native | Compose / Studio |
|------|--------------|------------------|
| Virtual device | Emulator via Android Studio | AVD in Device Manager |
| List devices | `adb devices` | same + Studio dropdown |
| Install app | CLI / Gradle | Run ▶ installs debug APK |
| JS logs | Metro console | N/A for pure Compose |
| Native logs | `adb logcat` / Flipper | **Logcat** window |
| Breakpoints | JS debugger | Kotlin breakpoints in Studio |
| Reload | Fast Refresh | Re-run / Apply Changes |
| iOS | Xcode Simulator | not in Android-only project |

## 6. Code Practice Setup

1. One running AVD **or** USB device with debugging on.
2. **View → Tool Windows → Logcat** open.
3. Paste Section 7; logs on button click.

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
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RnComposeWorkbookTheme

private const val TAG = "WorkbookDebug"

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        Log.d(TAG, "MainActivity onCreate — like console.log on mount")
        enableEdgeToEdge()
        setContent {
            RnComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    EmulatorDebugScreen(Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
private fun EmulatorDebugScreen(modifier: Modifier = Modifier) {
    val context = LocalContext.current
    var taps by remember { mutableIntStateOf(0) }
    val deviceHint = "${android.os.Build.MANUFACTURER} ${android.os.Build.MODEL}"

    Column(
        modifier = modifier.padding(24.dp).fillMaxSize(),
        verticalArrangement = Arrangement.spacedBy(10.dp)
    ) {
        Text("Emulator & Device", style = MaterialTheme.typography.headlineMedium)
        Text("Device: $deviceHint")
        Text("Package: ${context.packageName}")
        Text("Taps: $taps")
        Button(onClick = {
            taps++
            Log.d(TAG, "Button tapped, count=$taps")
        }) { Text("Log to Logcat") }
    }
}
```

## 8. How to Run

1. Start emulator or connect phone.
2. Run ▶ (or Debug 🐞 to set breakpoint on `Log.d` line).
3. Logcat → filter `tag:Workbook` or package name.
4. Tap button; see log lines.

## 9. Expected Output

- UI shows device manufacturer/model (emulator shows Google sdk_gphone etc.).
- Logcat: `MainActivity onCreate...` and tap logs with incrementing count.

## 10. Practice Task

1. Run on **emulator**; screenshot + note device name.
2. If you have a physical device, run once there too—compare Logcat process name (same package).
3. Set a breakpoint on `taps++`; Debug 🐞 and verify hit on tap.
4. Run `adb devices` in terminal; paste output into Section 11 bullets (redact serial if you want).

## 11. Practice Area

### My Practiced Code

```kotlin


```

### What I Changed

- 
- 
- 

## 12. Screenshot Proof

**Filename:** `02-android-project-basics-08-emulator-and-device-debugging.png`

Show app UI + ideally Logcat filtered to `Workbook` tag (one combined or two PNGs; prefer one with emulator visible).

## 13. Common Mistakes

- **Emulator not started before Run** — Studio may start it but slow; boot AVD first.
- **USB debugging off** — device unauthorized in `adb devices`.
- **Reading wrong Logcat process** — select your app process dropdown in Logcat.
- **Expecting Metro** — no JS bundle; logs are Kotlin/system.
- **ARM vs x86 image on Apple Silicon** — use ARM64 emulator images.
- **Multiple devices** — Studio prompts; pick explicitly.

## 14. Summary

Emulator + ADB are the same devices RN uses—Studio just centers them. `Log.d` + Logcat is your `console.log`; breakpoints are Kotlin-native. Get one AVD and one Logcat filter habit before deeper Compose UI modules.
