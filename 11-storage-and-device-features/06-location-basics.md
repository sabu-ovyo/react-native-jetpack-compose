# Location Basics

## 1. Goal

Learn the Android location permission and **fused location** pattern compared to `expo-location` or `@react-native-community/geolocation`—workbook demo checks permission and shows placeholder coordinates.

## 2. Why This Matters for React Native Developers

Location on Android requires manifest permissions, runtime grants, and Google Play Services location APIs (or Android framework APIs). RN modules hide this; native Android makes each step visible.

## 3. React Native Mental Model

```javascript
import * as Location from 'expo-location';

const { status } = await Location.requestForegroundPermissionsAsync();
const loc = await Location.getCurrentPositionAsync({});
```

## 4. Jetpack Compose Mental Model

```kotlin
// Permissions first, then FusedLocationProviderClient.getCurrentLocation(...)
```

Use `ACCESS_FINE_LOCATION` + runtime request before reading GPS.

## 5. React Native vs Jetpack Compose Comparison

| RN | Android |
|----|---------|
| `requestForegroundPermissionsAsync` | `RequestPermission` launcher |
| `getCurrentPositionAsync` | Fused Location Provider |
| Background location | separate permission + policy |
| Expo config plugin | Manifest + Gradle Play Services |

## 6. Code Practice Setup

**Manifest:**

```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```

**Gradle:**

```kotlin
implementation("com.google.android.gms:play-services-location:21.3.0")
```

## 7. Copy-Paste Working Code

**`MainActivity.kt`** — permission UI + mock coordinates until Play Services wired:

```kotlin
package com.example.rncomposeworkbook

import android.Manifest
import android.content.pm.PackageManager
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.rememberLauncherForActivityResult
import androidx.activity.compose.setContent
import androidx.activity.result.contract.ActivityResultContracts
import androidx.compose.foundation.layout.Column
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
                LocationBasicsDemo()
            }
        }
    }
}

@Composable
fun LocationBasicsDemo() {
    val context = LocalContext.current
    var status by remember { mutableStateOf("Permission not granted") }
    var coords by remember { mutableStateOf("Lat/Lng: —") }

    val launcher = rememberLauncherForActivityResult(
        ActivityResultContracts.RequestMultiplePermissions()
    ) { results ->
        val fine = results[Manifest.permission.ACCESS_FINE_LOCATION] == true
        status = if (fine) "Location permission granted" else "Permission denied"
        if (fine) {
            // Workbook placeholder — replace with FusedLocationProviderClient
            coords = "Lat/Lng: 37.421998 / -122.084000 (emulator mock)"
        }
    }

    Column(Modifier.padding(24.dp)) {
        Text("Location Basics")
        Text(status)
        Text(coords)
        Button(onClick = {
            val granted = ContextCompat.checkSelfPermission(
                context, Manifest.permission.ACCESS_FINE_LOCATION
            ) == PackageManager.PERMISSION_GRANTED
            if (granted) {
                status = "Already granted"
                coords = "Lat/Lng: 37.421998 / -122.084000 (emulator mock)"
            } else {
                launcher.launch(
                    arrayOf(
                        Manifest.permission.ACCESS_FINE_LOCATION,
                        Manifest.permission.ACCESS_COARSE_LOCATION
                    )
                )
            }
        }) {
            Text("Request & Read Location")
        }
    }
}
```

## 8. How to Run

Tap button on emulator with extended controls → Location set. Grant permission when prompted.

## 9. Expected Output

Permission status updates; mock coordinates display after grant.

## 10. Practice Task

1. Replace mock with `FusedLocationProviderClient.getCurrentLocation`.
2. Log location to Logcat with tag `LocationDemo`.
3. Compare background location policy to RN Expo docs.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot permission dialog + coordinates on screen.

Save as: `screenshots/11-storage/06-location.png`

## 13. Common Mistakes

- **Reading location without permission** — SecurityException.
- **Using emulator without setting mock location** — null or stale fixes.
- **Main thread location callbacks** — use proper APIs / coroutines.
- **Background tracking without disclosure** — Play Store policy violation.

## 14. Summary

Location = manifest permissions + runtime grant + Fused Location Provider. RN Expo wraps all three; Android exposes each step. Workbook demo starts with permissions and placeholder coords—extend with Play Services when ready.
