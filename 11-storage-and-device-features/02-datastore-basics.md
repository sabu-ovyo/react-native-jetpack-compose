# DataStore Basics

## 1. Goal

Replace raw SharedPreferences with **Preferences DataStore**—typed, coroutine-based key-value storage recommended for modern Android apps.

## 2. Why This Matters for React Native Developers

AsyncStorage is promise-based; DataStore is `Flow`-based—values emit updates to collectors like a tiny reactive store. If you have used MMKV or persisted Zustand, DataStore’s observe pattern will feel natural in ViewModels.

## 3. React Native Mental Model

```javascript
// read once
const theme = await AsyncStorage.getItem('theme');

// no built-in subscribe — often re-read on focus
```

## 4. Jetpack Compose Mental Model

```kotlin
val themeFlow: Flow<String> = dataStore.data.map { prefs ->
    prefs[THEME_KEY] ?: "light"
}

// In composable
val theme by themeFlow.collectAsState(initial = "light")
```

## 5. React Native vs Jetpack Compose Comparison

| Feature | AsyncStorage | DataStore |
|---------|--------------|-----------|
| Async API | suspend/Promise | `Flow`, coroutines |
| Type safety | string keys | `preferencesKeyOf` |
| Errors | manual try/catch | API throws on corruption |
| UI updates | manual refresh | collect Flow in Compose |

## 6. Code Practice Setup

**Gradle:**

```kotlin
dependencies {
    implementation("androidx.datastore:datastore-preferences:1.1.1")
}
```

Create `com.example.rncomposeworkbook.data.local.UserPreferencesDataStore.kt`.

## 7. Copy-Paste Working Code

**`UserPreferencesDataStore.kt`:**

```kotlin
package com.example.rncomposeworkbook.data.local

import android.content.Context
import androidx.datastore.preferences.core.edit
import androidx.datastore.preferences.core.stringPreferencesKey
import androidx.datastore.preferences.preferencesDataStore
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.map

private val Context.dataStore by preferencesDataStore(name = "user_preferences")

class UserPreferencesDataStore(private val context: Context) {
    private val usernameKey = stringPreferencesKey("username")

    val username: Flow<String> = context.dataStore.data.map { prefs ->
        prefs[usernameKey] ?: ""
    }

    suspend fun saveUsername(value: String) {
        context.dataStore.edit { prefs ->
            prefs[usernameKey] = value
        }
    }

    suspend fun clearUsername() {
        context.dataStore.edit { prefs ->
            prefs.remove(usernameKey)
        }
    }
}
```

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
import androidx.compose.runtime.collectAsState
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.rememberCoroutineScope
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.data.local.UserPreferencesDataStore
import kotlinx.coroutines.launch

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                DataStoreDemo()
            }
        }
    }
}

@Composable
fun DataStoreDemo() {
    val context = LocalContext.current
    val store = remember { UserPreferencesDataStore(context) }
    val savedUsername by store.username.collectAsState(initial = "")
    var input by remember { mutableStateOf("") }
    val scope = rememberCoroutineScope()

    Column(Modifier.fillMaxSize().padding(24.dp)) {
        Text("DataStore Basics")
        Text("Stored: ${savedUsername.ifBlank { "(none)" }}")
        OutlinedTextField(value = input, onValueChange = { input = it }, label = { Text("Username") })
        Button(onClick = { scope.launch { store.saveUsername(input) } }) { Text("Save") }
        Button(onClick = { scope.launch { store.clearUsername() } }) { Text("Clear") }
    }
}
```

## 8. How to Run

Save username, kill and relaunch app—Flow repopulates UI automatically without manual reload.

## 9. Expected Output

UI updates when save/clear completes; value survives process death.

## 10. Practice Task

1. Add `theme` key (`light` / `dark`) and toggle MaterialTheme in `MainActivity`.
2. Move DataStore access into a small repository class.
3. Compare Flow collection to RN `useEffect` re-read on focus.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot saved value + Logcat optional DataStore debug.

Save as: `screenshots/11-storage/02-datastore.png`

## 13. Common Mistakes

- **Multiple DataStore instances for same file name** — use single `preferencesDataStore` delegate per Context.
- **Calling `edit` on main thread for huge data** — still fine for strings; not for big blobs.
- **Blocking `runBlocking` in composable** — use `rememberCoroutineScope().launch`.
- **Mixing SharedPreferences + DataStore same keys** — pick one API per key.

## 14. Summary

DataStore is the modern AsyncStorage alternative: coroutines, `Flow`, type-safe keys. Collect in Compose with `collectAsState` for reactive UI. Use it for user settings and small persisted state in workbook projects.
