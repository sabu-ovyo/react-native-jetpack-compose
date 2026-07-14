# Permissions Basics

## 1. Goal

Request runtime permissions in Android—the equivalent of `PermissionsAndroid` / `react-native-permissions`—using a camera-free demo that requests **POST_NOTIFICATIONS** (API 33+) or **ACCESS_FINE_LOCATION** pattern in comments.

## 2. Why This Matters for React Native Developers

RN permissions are declared in `AndroidManifest.xml` plus requested at runtime via libraries. Android natively uses `ActivityResultContracts.RequestPermission()` and `checkSelfPermission`. Compose apps request from Activity or `rememberLauncherForActivityResult`.

## 3. React Native Mental Model

```javascript
import { PermissionsAndroid } from 'react-native';

const granted = await PermissionsAndroid.request(
  PermissionsAndroid.PERMISSIONS.CAMERA
);
```

## 4. Jetpack Compose Mental Model

```kotlin
val launcher = rememberLauncherForActivityResult(
    ActivityResultContracts.RequestPermission()
) { granted -> /* update state */ }

launcher.launch(Manifest.permission.CAMERA)
```

Manifest must declare permission too.

## 5. React Native vs Jetpack Compose Comparison

| Step | RN | Android |
|------|-----|---------|
| Declare | `AndroidManifest.xml` in `android/app` | `app/src/main/AndroidManifest.xml` |
| Request | RN Permissions API | `ActivityResultContracts` |
| Rationale | `shouldShowRequestPermissionRationale` | Same Android API |
| iOS | `Info.plist` | N/A on Android lesson |

## 6. Code Practice Setup

**Manifest (example — notifications on API 33+):**

```xml
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```

For location (later lesson):

```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

## 7. Copy-Paste Working Code

**`MainActivity.kt`:**

```kotlin
package com.example.rncomposeworkbook

import android.Manifest
import android.content.pm.PackageManager
import android.os.Build
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.rememberLauncherForActivityResult
import androidx.activity.compose.setContent
import androidx.activity.result.contract.ActivityResultContracts
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Button
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp
import androidx.core.content.ContextCompat

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                PermissionsDemo()
            }
        }
    }
}

@Composable
fun PermissionsDemo() {
    val context = LocalContext.current
    var status by remember { mutableStateOf("Not checked") }

    val permission = if (Build.VERSION.SDK_INT >= 33) {
        Manifest.permission.POST_NOTIFICATIONS
    } else {
        Manifest.permission.CAMERA // fallback demo permission on older APIs
    }

    val launcher = rememberLauncherForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { granted ->
        status = if (granted) "Granted" else "Denied"
    }

    fun checkCurrent() {
        val granted = ContextCompat.checkSelfPermission(
            context, permission
        ) == PackageManager.PERMISSION_GRANTED
        status = if (granted) "Already granted" else "Not granted"
    }

    Column(Modifier.fillMaxSize().padding(24.dp)) {
        Text("Permissions Basics")
        Text("Permission: $permission")
        Text("Status: $status")
        Button(onClick = { checkCurrent() }) { Text("Check") }
        Button(onClick = { launcher.launch(permission) }) { Text("Request") }
    }
}
```

Add to manifest as needed for chosen permission.

## 8. How to Run

Tap **Check**, then **Request**—system dialog appears. Grant/deny and observe status text.

## 9. Expected Output

Status updates to `Granted`, `Denied`, or `Already granted` depending on user choice.

## 10. Practice Task

1. Add rationale `Text` when `shouldShowRequestPermissionRationale` is true (in Activity extension).
2. Document RN `AndroidManifest` + JS request side-by-side in practice log.
3. List permissions needed for camera, location, notifications in a table.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot system permission dialog + app status text.

Save as: `screenshots/11-storage/04-permissions.png`

## 13. Common Mistakes

- **Manifest missing permission** — request succeeds never / SecurityException.
- **Requesting from composable without Activity result API** — use `rememberLauncherForActivityResult`.
- **Assuming grant persists across uninstall** — user can revoke in Settings.
- **Not handling permanent deny** — deep link to app settings.

## 14. Summary

Android permissions = manifest declaration + runtime request via Activity Result API. Compose wraps this with `rememberLauncherForActivityResult`. Same two-step model as RN—declare then request—with platform-native contracts instead of `react-native-permissions`.
