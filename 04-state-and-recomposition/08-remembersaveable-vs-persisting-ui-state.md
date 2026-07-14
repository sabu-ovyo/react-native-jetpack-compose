# rememberSaveable vs Persisting UI State

## 1. Goal

Learn how `rememberSaveable` preserves UI state across configuration changes (rotation) and process death—similar to persisting component state in React Native across app backgrounding or using AsyncStorage for form data.

## 2. Why This Matters for React Native Developers

When a user rotates their phone, Android destroys and recreates the Activity. Plain `remember` loses state. `rememberSaveable` auto-saves to the `Bundle` (like saved instance state). For longer persistence, you'd use DataStore or Room—this lesson focuses on surviving rotation.

## 3. React Native Mental Model

```tsx
// RN state survives rotation on Android if the Activity isn't destroyed
// For explicit persistence:
import AsyncStorage from "@react-native-async-storage/async-storage";

function NoteEditor() {
  const [text, setText] = useState("");

  useEffect(() => {
    AsyncStorage.getItem("draft").then(setText);
  }, []);

  useEffect(() => {
    AsyncStorage.setItem("draft", text);
  }, [text]);

  return <TextInput value={text} onChangeText={setText} />;
}
```

React Native doesn't auto-save on rotation—you handle persistence manually if needed.

## 4. Jetpack Compose Mental Model

```kotlin
@Composable
fun NoteEditor() {
    // Survives rotation and process death (if in Bundle size limits)
    var text by rememberSaveable { mutableStateOf("") }

    OutlinedTextField(
        value = text,
        onValueChange = { text = it },
        label = { Text("Draft") }
    )
}
```

One line replaces manual save/restore. Uses Android's `SavedStateRegistry` under the hood.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| In-memory state | `useState` | `remember { mutableStateOf }` |
| Survive rotation | Often automatic (dev mode) | Requires `rememberSaveable` |
| Explicit persistence | AsyncStorage / MMKV | `rememberSaveable`, DataStore, Room |
| Auto-save mechanism | Manual | Built into `rememberSaveable` |
| Process death recovery | Manual restore | `rememberSaveable` (Bundle) |
| Custom serialization | JSON.stringify | `Saver` interface for complex types |
| Size limits | Storage limits | ~1MB Bundle limit |

## 6. Code Practice Setup

- **File:** Replace entire `MainActivity.kt`.
- **Package:** `com.example.rncomposeworkbook`.
- **Action:** Paste Section 7, fix package/theme, click **Run**. Rotate the emulator to test.

## 7. Copy-Paste Working Code

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    RememberSaveableDemo(
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@Composable
fun RememberSaveableDemo(modifier: Modifier = Modifier) {
    // LOST on rotation
    var volatileCount by remember { mutableIntStateOf(0) }

    // SURVIVES rotation
    var savedCount by rememberSaveable { mutableIntStateOf(0) }
    var draftText by rememberSaveable { mutableStateOf("") }

    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp)
    ) {
        Text(
            text = "rememberSaveable vs Persisting State",
            style = MaterialTheme.typography.headlineSmall
        )
        Text(
            text = "Rotate the device (Ctrl+F11 / Cmd+Ctrl+Left-Right) to test.",
            style = MaterialTheme.typography.bodyMedium,
            color = MaterialTheme.colorScheme.primary
        )

        Text("Volatile (remember only):", style = MaterialTheme.typography.titleMedium)
        Text(
            text = "Count: $volatileCount — will reset on rotation",
            color = MaterialTheme.colorScheme.error
        )
        androidx.compose.material3.Button(onClick = { volatileCount++ }) {
            Text("Increment Volatile")
        }

        Text("Saved (rememberSaveable):", style = MaterialTheme.typography.titleMedium)
        Text(
            text = "Count: $savedCount — survives rotation ✓",
            color = MaterialTheme.colorScheme.primary
        )
        androidx.compose.material3.Button(onClick = { savedCount++ }) {
            Text("Increment Saved")
        }

        OutlinedTextField(
            value = draftText,
            onValueChange = { draftText = it },
            label = { Text("Draft note (also saved)") },
            modifier = Modifier.fillMaxWidth(),
            placeholder = { Text("Type something, then rotate...") }
        )
    }
}

@Preview(showBackground = true)
@Composable
private fun RememberSaveableDemoPreview() {
    RNComposeWorkbookTheme {
        RememberSaveableDemo()
    }
}
```

## 8. How to Run

1. Replace `MainActivity.kt` with the code above.
2. Run on emulator.
3. Increment both counters and type in the text field.
4. Rotate the emulator (Ctrl+F11 on Windows/Linux, Ctrl+Cmd+Left/Right on Mac).
5. Observe: volatile count resets, saved count and draft text persist.

## 9. Expected Output

Two counters and a text field. After rotation, the volatile counter resets to 0 while the saved counter and draft text retain their values.

## 10. Practice Task

Add a `rememberSaveable` for a `selectedTab: Int` controlling which of two tabs is active. Confirm the selected tab survives rotation.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified code here.
```

### What I Changed

- 

## 12. Screenshot Proof

Two screenshots: before rotation (with values entered) and after rotation (showing saved state persisted, volatile reset).

Suggested filename: `04-08-remembersaveable.png`

## 13. Common Mistakes

- **Using `rememberSaveable` for everything:** Only needed for state that must survive config changes. Overuse adds Bundle overhead.
- **Storing large objects:** Bundle has ~1MB limit. Use DataStore/Room for large data.
- **Non-saveable types without Saver:** Custom classes need a `Saver` implementation.
- **Confusing with ViewModel state:** ViewModel survives rotation too—use it for business logic state.

## 14. Summary

`rememberSaveable` is Compose's built-in answer to surviving configuration changes. Use it for UI state like form inputs, selected tabs, and scroll positions. For long-term persistence beyond process death, combine with DataStore or Room.
