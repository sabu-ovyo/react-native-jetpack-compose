# Platform-Specific Thinking

## 1. Goal

Recognize when to use Android-only APIs, expect/iOS parity gaps, and structure code like RN’s `Platform.OS` checks—using Kotlin source sets and pragmatic feature flags in Compose.

## 2. Why This Matters for React Native Developers

RN’s promise is cross-platform; Android-native Compose is **Android-only**. You will still hit vendor/API-level differences (Material You, permissions, foldables). Thinking in platform capabilities—not lowest-common-denominator abstractions—helps when you maintain both RN and native Android codebases.

## 3. React Native Mental Model

```javascript
import { Platform } from 'react-native';

if (Platform.OS === 'android') {
  // BackHandler, PermissionsAndroid, etc.
}
```

## 4. Jetpack Compose Mental Model

```kotlin
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
    // POST_NOTIFICATIONS permission
}

// Or split implementations:
// src/main/java/... shared
// src/androidTest/... tests
```

Compose is already Android-specific—no iOS branch in the same UI tree.

## 5. React Native vs Jetpack Compose Comparison

| RN cross-platform | Compose Android |
|-------------------|-----------------|
| `Platform.select` | API level checks / product flavors |
| Native modules per OS | Kotlin only in app module |
| Shared JS business logic | Shared domain Kotlin (optional KMP later) |
| Expo abstracts OS | You own manifest + Gradle |

## 6. Code Practice Setup

Demo in `MainActivity` showing API-level branching and “no iOS equivalent in this project” callout.

## 7. Copy-Paste Working Code

**`MainActivity.kt`:**

```kotlin
package com.example.rncomposeworkbook

import android.os.Build
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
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
                PlatformThinkingDemo()
            }
        }
    }
}

@Composable
fun PlatformThinkingDemo() {
    val notificationNote = if (Build.VERSION.SDK_INT >= 33) {
        "API 33+: request POST_NOTIFICATIONS at runtime"
    } else {
        "API < 33: notifications do not need POST_NOTIFICATIONS"
    }

    val storageNote = if (Build.VERSION.SDK_INT >= 29) {
        "Scoped storage: prefer Photo Picker / app-internal files"
    } else {
        "Legacy storage rules may apply on older devices"
    }

    Column(Modifier.fillMaxSize().padding(24.dp)) {
        Text("Platform-Specific Thinking")
        Text("SDK: ${Build.VERSION.SDK_INT} (${Build.VERSION.RELEASE})")
        Text(notificationNote)
        Text(storageNote)
        Text(
            "Compose workbook = Android-only UI. " +
                "Compare mentally to RN Platform.OS branches when porting features."
        )
    }
}
```

## 8. How to Run

Run on emulator with different API levels if possible (API 30 vs 34) and read differing notes.

## 9. Expected Output

Screen shows current SDK int and two conditional guidance strings.

## 10. Practice Task

1. List three RN `Platform.OS` checks you use today and Android-only replacements.
2. Create `debug` vs `release` build note in practice log (not code) for feature flags.
3. Research Kotlin Multiplatform when sharing logic with iOS—one paragraph.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot demo on two API levels or note SDK-specific text visible.

Save as: `screenshots/11-storage/10-platform-thinking.png`

## 13. Common Mistakes

- **Copying RN iOS assumptions into Android manifest** — read Android docs per feature.
- **Ignoring minSdk vs targetSdk** — behavior changes at runtime on newer APIs.
- **One permission flow for all API levels** — branch like lesson 04/07.
- **Expecting Expo plugin** — you configure Gradle and manifest manually.

## 14. Summary

Compose development is Android-native: use API level checks, manifest capabilities, and Gradle flavors instead of `Platform.OS`. RN developers should embrace explicit platform thinking per feature—notifications, storage, permissions—rather than assuming cross-platform modules hide the details.
