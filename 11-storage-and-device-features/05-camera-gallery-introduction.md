# Camera and Gallery Introduction

## 1. Goal

Understand how camera and gallery access work on Android compared to `expo-image-picker` or `react-native-image-picker`—with a workbook **stub UI** that documents manifest permissions and Activity Result flow without requiring a full camera implementation.

## 2. Why This Matters for React Native Developers

RN abstracts picking images into one async function. Android splits **taking a photo** (Camera intent / CameraX) vs **picking from gallery** (`ACTION_PICK` / Photo Picker). Permissions differ by API level (scoped storage). Knowing the map prevents copy-pasting broken manifest entries.

## 3. React Native Mental Model

```javascript
import { launchImageLibrary } from 'react-native-image-picker';

const result = await launchImageLibrary({ mediaType: 'photo' });
if (result.assets) setUri(result.assets[0].uri);
```

## 4. Jetpack Compose Mental Model

```kotlin
val pickMedia = rememberLauncherForActivityResult(
    ActivityResultContracts.PickVisualMedia()
) { uri -> selectedUri = uri }

pickMedia.launch(PickVisualMediaRequest(ActivityResultContracts.PickVisualMedia.ImageOnly))
```

Modern Android prefers Photo Picker—often **no storage permission** on API 33+.

## 5. React Native vs Jetpack Compose Comparison

| Task | RN library | Android |
|------|------------|---------|
| Gallery pick | `launchImageLibrary` | `PickVisualMedia` contract |
| Camera capture | `launchCamera` | `TakePicture` contract or CameraX |
| Display image | `<Image source={{ uri }}>` | `AsyncImage` with Coil |
| Permissions | library docs | `CAMERA`, storage rules vary |

## 6. Code Practice Setup

**Gradle (image loading):**

```kotlin
implementation("io.coil-kt:coil-compose:2.7.0")
```

**Manifest:**

```xml
<uses-permission android:name="android.permission.CAMERA" />
<!-- Storage permissions depend on API level — prefer Photo Picker -->
```

## 7. Copy-Paste Working Code

**`MainActivity.kt`:**

```kotlin
package com.example.rncomposeworkbook

import android.net.Uri
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.rememberLauncherForActivityResult
import androidx.activity.compose.setContent
import androidx.activity.result.PickVisualMediaRequest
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
import androidx.compose.ui.unit.dp

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                GalleryIntroDemo()
            }
        }
    }
}

@Composable
fun GalleryIntroDemo() {
    var selectedUri by remember { mutableStateOf<Uri?>(null) }

    val pickMedia = rememberLauncherForActivityResult(
        ActivityResultContracts.PickVisualMedia()
    ) { uri -> selectedUri = uri }

    Column(Modifier.fillMaxSize().padding(24.dp)) {
        Text("Camera & Gallery Introduction")
        Text("Selected URI: ${selectedUri?.toString() ?: "(none)"}")
        Button(onClick = {
            pickMedia.launch(PickVisualMediaRequest(ActivityResultContracts.PickVisualMedia.ImageOnly))
        }) {
            Text("Pick Image from Gallery")
        }
        Text(
            "Camera capture uses TakePicture contract + FileProvider — " +
                "see practice task for full CameraX setup."
        )
    }
}
```

## 8. How to Run

Tap **Pick Image**—system picker opens. Choose an image; URI displays as string.

## 9. Expected Output

`content://` URI shown after selection; no image preview required for intro lesson.

## 10. Practice Task

1. Add Coil `AsyncImage` to preview selected URI.
2. Research `FileProvider` setup for `TakePicture` camera capture.
3. Compare steps to `expo-image-picker` in practice log.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot gallery picker or selected URI on screen.

Save as: `screenshots/11-storage/05-camera-gallery.png`

## 13. Common Mistakes

- **Requesting broad storage permission on API 33+** — use Photo Picker when possible.
- **Missing `FileProvider` for camera output** — `FileUriExposedException`.
- **Assuming RN URI rules** — Android uses `content://` URIs.
- **Loading large images on main thread** — use Coil/Glide.

## 14. Summary

Gallery picking uses `PickVisualMedia` Activity Result in Compose; camera needs `TakePicture` + `FileProvider` or CameraX. RN libraries bundle these; on native Android you assemble contracts, manifest, and image loaders explicitly. Start with gallery pick; add camera when needed.
