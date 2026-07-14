# Common Emulator Errors

## 1. Goal

Fix frequent Android Emulator issues—no network, stale Google Play image, insufficient storage, HAXM/ARM acceleration—and relate them to RN Android emulator troubleshooting you may already know.

## 2. Why This Matters for React Native Developers

Same emulator runs RN and Compose apps. Networking lessons fail if emulator has no internet; API 34 images behave differently for permissions. Knowing Device Manager fixes applies to both stacks.

## 3. React Native Mental Model

```
Unable to load script / Metro connection issues
Emulator: cold boot, wipe data, check adb devices
```

## 4. Jetpack Compose Mental Model

```
java.net.UnknownHostException (no DNS on emulator)
Emulator: Extended controls → Settings → Proxy/DNS
```

No Metro—but INSTALL_FAILED, ANR, and network errors still appear.

## 5. React Native vs Jetpack Compose Comparison

| Symptom | RN cause | Compose cause |
|---------|----------|---------------|
| Red error screen | JS bundle | Logcat exception |
| White screen | JS crash | Compose exception / theme |
| No API data | Metro + API | INTERNET permission / emulator network |
| Slow boot | same emulator | same emulator |

## 6. Code Practice Setup

1. Open your one local Compose project in Android Studio.
2. Open `app/src/main/java/.../MainActivity.kt` and **replace the entire file** with the code in section 7.
3. Replace `package com.example.rncomposeworkbook` with your real package if different.
4. Ensure `AndroidManifest.xml` includes `<uses-permission android:name="android.permission.INTERNET" />`.
5. Run with the Android Studio **Run** button on an emulator.

## 7. Copy-Paste Working Code

**File:** `app/src/main/java/.../MainActivity.kt` (full replacement)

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
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.rememberCoroutineScope
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch
import kotlinx.coroutines.withContext
import java.net.HttpURLConnection
import java.net.URL

private const val TAG = "EmulatorDemo"

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { MaterialTheme { EmulatorNetworkProbe() } }
    }
}

@Composable
fun EmulatorNetworkProbe() {
    var result by remember { mutableStateOf("Tap probe") }
    val scope = rememberCoroutineScope()

    Column(Modifier.padding(24.dp)) {
        Text("Emulator Network Probe")
        Text(result)
        Button(onClick = {
            scope.launch {
                result = "Probing..."
                result = withContext(Dispatchers.IO) {
                    try {
                        val conn = URL("https://jsonplaceholder.typicode.com/posts/1")
                            .openConnection() as HttpURLConnection
                        conn.responseCode.toString().also {
                            Log.d(TAG, "HTTP code: $it")
                        }
                    } catch (e: Exception) {
                        Log.e(TAG, "Probe failed", e)
                        "FAIL: ${e.message}"
                    }
                }
            }
        }) { Text("Probe HTTPS") }
    }
}
```

## 8. How to Run

Run probe on emulator. If FAIL: cold boot emulator, check Mac network, disable VPN, verify DNS.

## 9. Expected Output

Success: `200`. Failure: `FAIL: Unable to resolve host...` with stack in Logcat.

## 10. Practice Task

1. Document your fix steps when probe fails.
2. Create second AVD with different API level; compare permission behavior.
3. List RN `adb reverse` uses vs pure Compose (often none).

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot successful probe OR emulator settings fix window.

Save as: `screenshots/12-debugging/05-emulator-errors.png`

## 13. Common Mistakes

- **Airplane mode on emulator** — networking lessons fail.
- **Wrong AVD image (no Play Store)** — Google APIs missing for FCM/location tests.
- **Disk full AVD** — wipe data in Device Manager.
- **Assuming Metro fix helps Compose** — check Logcat instead.

## 14. Summary

Emulator issues are stack-agnostic: network, storage, API level, acceleration. Use a small network probe in `MainActivity` to verify environment before debugging Retrofit. Same Device Manager tools RN Android builds use.
