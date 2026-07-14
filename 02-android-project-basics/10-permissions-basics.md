# Permissions Basics

## 1. Goal

Declare Android permissions in the manifest and request **dangerous** permissions at runtime—mapping to `PermissionsAndroid`, Expo `permissions`, and iOS `Info.plist` usage strings from React Native.

## 2. Why This Matters for React Native Developers

Camera, location, notifications, and storage require user consent on modern Android. RN abstracts with `PermissionsAndroid.request()` or Expo modules. Compose uses the same Android platform: **declare** in manifest, **request** at runtime for dangerous permissions, handle denial in UI. Storage/permissions lessons in later workbook folders assume you understand this two-step model.

## 3. React Native Mental Model

```typescript
import { PermissionsAndroid, Platform } from 'react-native';

async function askCamera() {
  if (Platform.OS !== 'android') return;
  const granted = await PermissionsAndroid.request(
    PermissionsAndroid.PERMISSIONS.CAMERA
  );
  return granted === PermissionsAndroid.RESULTS.GRANTED;
}
```

Expo:

```json
{ "expo": { "plugins": [["expo-camera", { ... }]] } }
```

Manifest merged at build time.

## 4. Jetpack Compose Mental Model

**1. Manifest** (`AndroidManifest.xml`):

```xml
<uses-permission android:name="android.permission.CAMERA" />
```

**2. Runtime** (Activity Result API — modern pattern):

```kotlin
val launcher = rememberLauncherForActivityResult(
    ActivityResultContracts.RequestPermission()
) { granted -> /* update UI state */ }

launcher.launch(Manifest.permission.CAMERA)
```

Check before request:

```kotlin
ContextCompat.checkSelfPermission(context, Manifest.permission.CAMERA) ==
    PackageManager.PERMISSION_GRANTED
```

## 5. React Native vs Jetpack Compose Comparison

| Step | React Native | Android Compose |
|------|--------------|-----------------|
| Declare | manifest merge / Expo config | `<uses-permission>` in manifest |
| Request | `PermissionsAndroid` | `rememberLauncherForActivityResult` |
| Check status | `check` / module APIs | `checkSelfPermission` |
| Rationale UI | manual Alert | `shouldShowRequestPermissionRationale` |
| iOS strings | `Info.plist` | N/A on Android-only |
| Normal permissions | auto-granted at install | auto-granted (e.g. network) |
| Dangerous | runtime prompt | runtime prompt |

## 6. Code Practice Setup

1. Add to `AndroidManifest.xml` **before** `<application>`:

```xml
<uses-permission android:name="android.permission.CAMERA" />
```

2. Paste Section 7 `MainActivity.kt` (camera permission UI only—no camera preview yet).

3. Use **emulator** with virtual camera or physical device.

## 7. Copy-Paste Working Code

```kotlin
package com.example.rncomposeworkbook

import android.Manifest
import android.content.pm.PackageManager
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.rememberLauncherForActivityResult
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.activity.result.contract.ActivityResultContracts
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
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp
import androidx.core.content.ContextCompat
import com.example.rncomposeworkbook.ui.theme.RnComposeWorkbookTheme

sealed class PermissionUiState {
    data object NotRequested : PermissionUiState()
    data object Granted : PermissionUiState()
    data object Denied : PermissionUiState()
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RnComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    PermissionsScreen(Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
private fun PermissionsScreen(modifier: Modifier = Modifier) {
    val context = LocalContext.current
    var state by remember { mutableStateOf<PermissionUiState>(PermissionUiState.NotRequested) }

    fun refreshGranted() {
        val granted = ContextCompat.checkSelfPermission(
            context,
            Manifest.permission.CAMERA
        ) == PackageManager.PERMISSION_GRANTED
        state = if (granted) PermissionUiState.Granted else PermissionUiState.Denied
    }

    val launcher = rememberLauncherForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { isGranted ->
        state = if (isGranted) PermissionUiState.Granted else PermissionUiState.Denied
    }

    val statusText = when (state) {
        PermissionUiState.NotRequested -> "Camera: not requested yet"
        PermissionUiState.Granted -> "Camera: GRANTED ✓"
        PermissionUiState.Denied -> "Camera: DENIED — check Settings"
    }

    Column(
        modifier = modifier.padding(24.dp).fillMaxSize(),
        verticalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        Text("Permissions Basics", style = MaterialTheme.typography.headlineMedium)
        Text("Manifest declares CAMERA; runtime asks user")
        Text(statusText, style = MaterialTheme.typography.titleMedium)
        Button(onClick = { launcher.launch(Manifest.permission.CAMERA) }) {
            Text("Request CAMERA")
        }
        Button(onClick = { refreshGranted() }) {
            Text("Refresh status")
        }
    }
}
```

## 8. How to Run

1. Confirm manifest permission added.
2. Run ▶ on emulator/device.
3. Tap **Request CAMERA** → system dialog → Allow or Deny.
4. Tap **Refresh status** after changing mind in system Settings (optional).

## 9. Expected Output

- **Allow:** status shows `GRANTED ✓`
- **Deny:** status shows `DENIED`
- No crash on deny (UI still usable)
- Logcat may show permission grant messages (system)

## 10. Practice Task

1. Deny permission once; screenshot denied state.
2. Grant via Settings → Apps → your app → Permissions → Camera; **Refresh** → screenshot granted.
3. Add `Text` explaining RN equivalent (`PermissionsAndroid.request`) in your words.
4. Try removing manifest `<uses-permission>` — note request still shows but feature broken; restore permission.
5. Section 11 paste + bullets.

## 11. Practice Area

### My Practiced Code

```kotlin


```

### What I Changed

- 
- 
- 

## 12. Screenshot Proof

**Filename:** `02-android-project-basics-10-permissions-basics.png`

Capture **granted** state UI (preferred) or system permission dialog while visible.

## 13. Common Mistakes

- **Request without manifest declaration** — grant may never work correctly.
- **Assuming grant persists across uninstall** — permissions reset on reinstall.
- **Using deprecated `requestPermissions` directly in Activity** — prefer Activity Result API in Compose.
- **Not handling denial** — provide Settings path message like RN UX.
- **Testing camera open without permission** — SecurityException; request first (later camera lesson).
- **Forgetting emulator extended controls** — virtual camera can be enabled for future lessons.

## 14. Summary

Android permissions = manifest declaration + runtime prompt for dangerous ones—same platform rules RN abstracts. `rememberLauncherForActivityResult` is your Compose-native `PermissionsAndroid.request`; pair with sealed UI state like any RN permission hook return value.
