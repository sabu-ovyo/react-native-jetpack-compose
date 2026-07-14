# TextField vs TextInput

## 1. Goal

Build a controlled single-line text input with Material 3 `TextField`, mapping React Native's `TextInput` mental model to Compose.

## 2. Why This Matters for React Native Developers

Text input is foundational for search bars, chat, and forms. RN's controlled `TextInput` pattern (`value` + `onChangeText`) maps directly to Compose `TextField` (`value` + `onValueChange`).

## 3. React Native Mental Model

```tsx
const [name, setName] = useState("");

<TextInput
  value={name}
  onChangeText={setName}
  placeholder="Enter your name"
  style={{ borderWidth: 1, padding: 12 }}
/>
<Text>Name: {name}</Text>
```

## 4. Jetpack Compose Mental Model

```kotlin
var name by remember { mutableStateOf("") }

TextField(
    value = name,
    onValueChange = { name = it },
    placeholder = { Text("Enter your name") }
)
Text("Name: $name")
```

State lives in `remember { mutableStateOf }`; the field is fully controlled.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Basic input | `TextInput` | `TextField` / `OutlinedTextField` |
| Value binding | `value` | `value` |
| Change handler | `onChangeText` | `onValueChange` |
| Placeholder | `placeholder` | `placeholder = { Text() }` |
| Label | `placeholder` or floating label libs | `label = { Text() }` |
| Secure entry | `secureTextEntry` | `visualTransformation = PasswordVisualTransformation()` |
| Keyboard type | `keyboardType` | `keyboardOptions = KeyboardOptions` |
| Styling | `style` prop | `Modifier` + Material theme |

## 6. Code Practice Setup

- **File:** Replace `MainActivity.kt` in your local Compose project.
- **Package:** `com.example.rncomposeworkbook`.
- **Dependencies:** Material 3 Compose template.
- **Action:** Paste Section 7 code, fix package/theme, then **Run**.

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
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.material3.TextField
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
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
                    TextFieldDemo(modifier = Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
fun TextFieldDemo(modifier: Modifier = Modifier) {
    var name by remember { mutableStateOf("") }

    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp)
    ) {
        Text("TextField vs TextInput", style = MaterialTheme.typography.headlineSmall)
        Text(
            "Controlled input — value + onValueChange, like RN.",
            style = MaterialTheme.typography.bodyMedium
        )
        TextField(
            value = name,
            onValueChange = { name = it },
            modifier = Modifier.fillMaxWidth(),
            label = { Text("Your name") },
            placeholder = { Text("Enter your name") },
            singleLine = true
        )
        Text(
            text = if (name.isBlank()) "Type something above" else "Hello, $name!",
            style = MaterialTheme.typography.titleMedium
        )
        Text(
            text = "Character count: ${name.length}",
            style = MaterialTheme.typography.bodySmall
        )
    }
}

@Preview(showBackground = true)
@Composable
private fun TextFieldDemoPreview() {
    RNComposeWorkbookTheme {
        TextFieldDemo()
    }
}
```

## 8. How to Run

1. Paste into `MainActivity.kt`, fix package/theme.
2. Run and type in the text field.
3. Watch greeting and character count update live.

## 9. Expected Output

A labeled text field with placeholder. Below it, a greeting updates as you type and a character count increments.

## 10. Practice Task

Clear the field with a **Reset** button. Disable the field when name length exceeds 20 characters. Switch to `OutlinedTextField` and compare visuals.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Show the field with text entered and the live greeting visible.

Suggested filename: `07-01-textfield-vs-textinput.png`

## 13. Common Mistakes

- **Omitting `remember`:** Text resets on every recomposition.
- **Using default parameter for initial value only:** Must use `value = state`, not `initialValue` pattern (that is `BasicTextField`).
- **Forgetting `singleLine = true`:** Multiline behavior may surprise on single-line inputs.
- **Unbounded TextField in Row:** Give `Modifier.weight(1f)` or `fillMaxWidth()`.

## 14. Summary

`TextField` is Compose's controlled text input—same data flow as RN `TextInput`. Hold state in `remember { mutableStateOf("") }`, bind with `value`/`onValueChange`, and layer labels, placeholders, and keyboard options as needed.
