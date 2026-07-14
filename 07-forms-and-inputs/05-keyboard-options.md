# Keyboard Options

## 1. Goal

Configure keyboard type, capitalization, and IME actions on text fields—mapping React Native `TextInput` keyboard props to Compose `KeyboardOptions` and `KeyboardActions`.

## 2. Why This Matters for React Native Developers

Wrong keyboard types frustrate users—email fields need `@`, numbers need numeric pad, search needs Search action. RN uses `keyboardType`, `autoCapitalize`, and `returnKeyType`; Compose uses `KeyboardOptions` and `KeyboardActions`.

## 3. React Native Mental Model

```tsx
<TextInput
  keyboardType="email-address"
  autoCapitalize="none"
  returnKeyType="next"
  onSubmitEditing={() => passwordRef.current?.focus()}
/>

<TextInput
  keyboardType="numeric"
  returnKeyType="done"
/>
```

## 4. Jetpack Compose Mental Model

```kotlin
OutlinedTextField(
    keyboardOptions = KeyboardOptions(
        keyboardType = KeyboardType.Email,
        capitalization = KeyboardCapitalization.None,
        imeAction = ImeAction.Next
    ),
    keyboardActions = KeyboardActions(onNext = { focusManager.moveFocus(FocusDirection.Down) })
)
```

Use `LocalFocusManager` to move focus between fields.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Keyboard type | `keyboardType` | `KeyboardOptions.keyboardType` |
| Capitalization | `autoCapitalize` | `KeyboardOptions.capitalization` |
| Return key | `returnKeyType` | `KeyboardOptions.imeAction` |
| Submit action | `onSubmitEditing` | `KeyboardActions(onDone/onNext/...)` |
| Focus next field | `ref.focus()` | `FocusManager.moveFocus()` |
| Hide keyboard | `Keyboard.dismiss()` | `focusManager.clearFocus()` |
| Auto-correct | `autoCorrect` | `KeyboardOptions(autoCorrect = )` |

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
import androidx.compose.foundation.text.KeyboardActions
import androidx.compose.foundation.text.KeyboardOptions
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.focus.FocusDirection
import androidx.compose.ui.platform.LocalFocusManager
import androidx.compose.ui.text.input.ImeAction
import androidx.compose.ui.text.input.KeyboardCapitalization
import androidx.compose.ui.text.input.KeyboardType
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
                    KeyboardOptionsDemo(modifier = Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
fun KeyboardOptionsDemo(modifier: Modifier = Modifier) {
    var email by remember { mutableStateOf("") }
    var phone by remember { mutableStateOf("") }
    var note by remember { mutableStateOf("") }
    val focusManager = LocalFocusManager.current

    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        Text("Keyboard Options", style = MaterialTheme.typography.headlineSmall)
        Text(
            "Email → Phone → Note. Use keyboard Next/Done actions.",
            style = MaterialTheme.typography.bodyMedium
        )

        OutlinedTextField(
            value = email,
            onValueChange = { email = it },
            label = { Text("Email") },
            modifier = Modifier.fillMaxWidth(),
            singleLine = true,
            keyboardOptions = KeyboardOptions(
                keyboardType = KeyboardType.Email,
                capitalization = KeyboardCapitalization.None,
                imeAction = ImeAction.Next
            ),
            keyboardActions = KeyboardActions(
                onNext = { focusManager.moveFocus(FocusDirection.Down) }
            )
        )
        OutlinedTextField(
            value = phone,
            onValueChange = { phone = it.filter { c -> c.isDigit() || c == '+' || c == '-' } },
            label = { Text("Phone") },
            modifier = Modifier.fillMaxWidth(),
            singleLine = true,
            keyboardOptions = KeyboardOptions(
                keyboardType = KeyboardType.Phone,
                imeAction = ImeAction.Next
            ),
            keyboardActions = KeyboardActions(
                onNext = { focusManager.moveFocus(FocusDirection.Down) }
            )
        )
        OutlinedTextField(
            value = note,
            onValueChange = { note = it },
            label = { Text("Note") },
            modifier = Modifier.fillMaxWidth(),
            minLines = 2,
            keyboardOptions = KeyboardOptions(
                capitalization = KeyboardCapitalization.Sentences,
                imeAction = ImeAction.Done
            ),
            keyboardActions = KeyboardActions(
                onDone = { focusManager.clearFocus() }
            )
        )

        Text("Email: $email", style = MaterialTheme.typography.bodySmall)
        Text("Phone: $phone", style = MaterialTheme.typography.bodySmall)
    }
}

@Preview(showBackground = true)
@Composable
private fun KeyboardOptionsDemoPreview() {
    RNComposeWorkbookTheme {
        KeyboardOptionsDemo()
    }
}
```

## 8. How to Run

1. Paste into `MainActivity.kt`, fix package/theme.
2. Run on emulator, tap each field and observe keyboard type changes.
3. Press **Next** on keyboard to move between fields; **Done** dismisses focus.

## 9. Expected Output

Three fields with appropriate keyboards: email (@ layout), phone (numeric pad), note (sentences capitalization). IME actions move focus or dismiss keyboard.

## 10. Practice Task

Add a search field with `ImeAction.Search` that clears focus on search. Add `KeyboardType.Number` field for age. Test on physical device—emulator keyboard differs slightly.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Capture email field focused with email keyboard visible (show @ key if visible on your emulator).

Suggested filename: `07-05-keyboard-options.png`

## 13. Common Mistakes

- **Expecting Next without KeyboardActions:** IME button appears but does nothing—wire `onNext`.
- **Multiline field with ImeAction.Next:** Use singleLine or handle newline carefully.
- **Not clearing focus on Done:** Keyboard stays open—call `focusManager.clearFocus()`.
- **Wrong KeyboardType for decimals:** Use `KeyboardType.Decimal` for prices, not Number.

## 14. Summary

`KeyboardOptions` + `KeyboardActions` replace RN's keyboard props. Match keyboard type to field semantics, chain fields with `ImeAction.Next` and `FocusManager`, and dismiss with `Done`. Small details that make forms feel native.
