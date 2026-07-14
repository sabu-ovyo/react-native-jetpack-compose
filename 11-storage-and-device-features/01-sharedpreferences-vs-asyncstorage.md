# SharedPreferences vs AsyncStorage

## 1. Goal

Persist simple key-value data with **SharedPreferences** in `MainActivity`—the closest built-in analogue to React Native’s `@react-native-async-storage/async-storage`.

## 2. Why This Matters for React Native Developers

AsyncStorage stores strings for onboarding flags, tokens, theme choice. SharedPreferences (and modern **DataStore**) fill that role on Android. Use them for small primitives, not large JSON blobs or relational data.

## 3. React Native Mental Model

```javascript
import AsyncStorage from '@react-native-async-storage/async-storage';

await AsyncStorage.setItem('username', 'Alex');
const name = await AsyncStorage.getItem('username');
```

## 4. Jetpack Compose Mental Model

```kotlin
val prefs = getSharedPreferences("workbook_prefs", Context.MODE_PRIVATE)
prefs.edit().putString("username", "Alex").apply()
val name = prefs.getString("username", null)
```

For Compose, read/write from `LaunchedEffect` or ViewModel—not during composition directly.

## 5. React Native vs Jetpack Compose Comparison

| Topic | AsyncStorage | SharedPreferences |
|-------|--------------|-------------------|
| API style | async Promise | sync (use background for heavy work) |
| Types | strings only (manual JSON) | typed getters (`Int`, `Boolean`, etc.) |
| Modern replacement | MMKV, SecureStore | **DataStore** (lesson 02) |
| Scope | per app install | per app install |

## 6. Code Practice Setup

1. No extra Gradle dependencies for SharedPreferences.
2. Demo in `MainActivity` with `remember` + `SharedPreferences`.
3. Use private prefs name: `rn_compose_workbook_prefs`.

## 7. Copy-Paste Working Code

**`app/src/main/java/com/example/rncomposeworkbook/MainActivity.kt`**

```kotlin
package com.example.rncomposeworkbook

import android.content.Context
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
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp

private const val PREFS_NAME = "rn_compose_workbook_prefs"
private const val KEY_USERNAME = "username"

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                SharedPreferencesDemo()
            }
        }
    }
}

@Composable
fun SharedPreferencesDemo() {
    val context = LocalContext.current
    val prefs = remember { context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE) }

    var input by remember { mutableStateOf("") }
    var saved by remember {
        mutableStateOf(prefs.getString(KEY_USERNAME, "") ?: "")
    }

    Column(Modifier.fillMaxSize().padding(24.dp)) {
        Text("SharedPreferences vs AsyncStorage")
        Text("Saved username: ${saved.ifBlank { "(none)" }}")
        OutlinedTextField(
            value = input,
            onValueChange = { input = it },
            label = { Text("Username") }
        )
        Button(onClick = {
            prefs.edit().putString(KEY_USERNAME, input).apply()
            saved = input
        }) {
            Text("Save")
        }
        Button(onClick = {
            prefs.edit().remove(KEY_USERNAME).apply()
            saved = ""
            input = ""
        }) {
            Text("Clear")
        }
    }
}
```

## 8. How to Run

1. Enter a username, tap **Save**, restart app—value persists.
2. Tap **Clear** and restart—value gone.

## 9. Expected Output

Saved username displays after relaunch until cleared.

## 10. Practice Task

1. Add a “last opened” timestamp with `putLong` / `getLong`.
2. Store onboarding `Boolean` flag and show welcome message once.
3. Note why DataStore is preferred for new code (next lesson).

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot before/after app restart showing persisted username.

Save as: `screenshots/11-storage/01-sharedpreferences.png`

## 13. Common Mistakes

- **Using `commit()` on main thread for large writes** — `apply()` is async; still keep values small.
- **Storing large JSON strings** — use DataStore or Room.
- **Global prefs name collisions** — use app-specific name.
- **Reading prefs on every recomposition without remember** — cache instance.

## 14. Summary

SharedPreferences is Android’s simple key-value store—AsyncStorage’s cousin. Fine for flags and small settings in workbook demos via `MainActivity`. Prefer DataStore for type-safe, coroutine-friendly storage in new projects.
