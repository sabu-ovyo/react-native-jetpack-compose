# File Storage Basics

## 1. Goal

Read and write text files in app-internal storage—similar to `react-native-fs` writing to app documents directory, without needing legacy external storage permissions for private files.

## 2. Why This Matters for React Native Developers

RN `DocumentDirectoryPath` maps to Android internal storage for app-private files. Scoped storage limits shared external access; internal `filesDir` and `cacheDir` remain straightforward for logs, exports, and caches.

## 3. React Native Mental Model

```javascript
import RNFS from 'react-native-fs';

const path = RNFS.DocumentDirectoryPath + '/notes.txt';
await RNFS.writeFile(path, 'Hello', 'utf8');
const text = await RNFS.readFile(path);
```

## 4. Jetpack Compose Mental Model

```kotlin
val file = File(context.filesDir, "notes.txt")
file.writeText("Hello")
val text = file.readText()
```

Use coroutines with `Dispatchers.IO` for larger files.

## 5. React Native vs Jetpack Compose Comparison

| RN | Android |
|----|---------|
| `DocumentDirectoryPath` | `context.filesDir` |
| `CachesDirectoryPath` | `context.cacheDir` |
| Share file | `FileProvider` + intent | same |
| Permissions | often none for private | none for internal storage |

## 6. Code Practice Setup

No extra permissions for internal `filesDir`. Create demo in `MainActivity`.

## 7. Copy-Paste Working Code

**`MainActivity.kt`:**

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Button
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.rememberCoroutineScope
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch
import kotlinx.coroutines.withContext
import java.io.File

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                FileStorageDemo()
            }
        }
    }
}

@Composable
fun FileStorageDemo() {
    val context = LocalContext.current
    val scope = rememberCoroutineScope()
    var input by remember { mutableStateOf("Hello from Compose file storage") }
    var readBack by remember { mutableStateOf("(not read yet)") }
    val file = remember { File(context.filesDir, "workbook_notes.txt") }

    Column(Modifier.fillMaxSize().padding(24.dp)) {
        Text("File Storage Basics")
        Text("Path: ${file.absolutePath}")
        OutlinedTextField(value = input, onValueChange = { input = it }, label = { Text("Content") })
        Button(onClick = {
            scope.launch {
                withContext(Dispatchers.IO) { file.writeText(input) }
                readBack = "Wrote ${input.length} chars"
            }
        }) { Text("Write File") }
        Button(onClick = {
            scope.launch {
                readBack = withContext(Dispatchers.IO) {
                    if (file.exists()) file.readText() else "File missing"
                }
            }
        }) { Text("Read File") }
        Text("Result: $readBack")
    }
}
```

## 8. How to Run

Write text, read back, restart app—file persists in internal storage until app uninstall.

## 9. Expected Output

Read shows written content; path under `/data/data/com.example.rncomposeworkbook/files/`.

## 10. Practice Task

1. List all files in `filesDir` in Logcat on read.
2. Write JSON serialized posts cache to file from networking lesson.
3. Compare internal vs external storage permissions table in practice log.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot app showing file path and read content.

Save as: `screenshots/11-storage/08-file-storage.png`

## 13. Common Mistakes

- **Writing large files on main thread** — use `Dispatchers.IO`.
- **Expecting external path without permission** — use MediaStore/SAF for shared storage.
- **Hardcoding external `/sdcard/` paths** — breaks on scoped storage.
- **Storing secrets unencrypted** — use EncryptedSharedPreferences / EncryptedFile.

## 14. Summary

App-private files use `context.filesDir` with standard Kotlin `File` IO—no permission for internal storage. Maps to RN document directory patterns. Use coroutines for IO; use Room/DataStore when structured data fits better than raw files.
