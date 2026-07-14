# OutlinedTextField Basics

## 1. Goal

Use `OutlinedTextField` for bordered form inputs—the common Material Design style—and understand when to pick it over filled `TextField`.

## 2. Why This Matters for React Native Developers

RN apps often simulate outlined inputs with custom `TextInput` styles. Compose ships `OutlinedTextField` with built-in label animation, error display, and leading/trailing icons—less custom styling needed.

## 3. React Native Mental Model

```tsx
<TextInput
  value={email}
  onChangeText={setEmail}
  placeholder="Email"
  style={{
    borderWidth: 1,
    borderColor: "#999",
    borderRadius: 8,
    padding: 12,
  }}
/>
```

## 4. Jetpack Compose Mental Model

```kotlin
OutlinedTextField(
    value = email,
    onValueChange = { email = it },
    label = { Text("Email") },
    isError = !isValid,
    supportingText = { if (!isValid) Text("Invalid email") }
)
```

Material handles border, label float, and error colors automatically.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Outlined look | Custom border styles | `OutlinedTextField` |
| Filled look | Background color in style | `TextField` (filled) |
| Floating label | Manual or library | Built-in via `label` |
| Error state | Red border + helper text | `isError` + `supportingText` |
| Leading icon | Left component in row | `leadingIcon = { Icon() }` |
| Trailing icon | Right button | `trailingIcon = { IconButton() }` |
| Read-only | `editable={false}` | `readOnly = true` |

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
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Clear
import androidx.compose.material.icons.filled.Email
import androidx.compose.material3.Icon
import androidx.compose.material3.IconButton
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
                    OutlinedTextFieldDemo(modifier = Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
fun OutlinedTextFieldDemo(modifier: Modifier = Modifier) {
    var email by remember { mutableStateOf("") }
    val isValid = email.contains("@") && email.contains(".")

    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp)
    ) {
        Text("OutlinedTextField Basics", style = MaterialTheme.typography.headlineSmall)
        Text(
            "Bordered Material input with label, icons, and error.",
            style = MaterialTheme.typography.bodyMedium
        )
        OutlinedTextField(
            value = email,
            onValueChange = { email = it },
            modifier = Modifier.fillMaxWidth(),
            label = { Text("Email address") },
            placeholder = { Text("you@example.com") },
            leadingIcon = {
                Icon(Icons.Default.Email, contentDescription = "Email")
            },
            trailingIcon = {
                if (email.isNotEmpty()) {
                    IconButton(onClick = { email = "" }) {
                        Icon(Icons.Default.Clear, contentDescription = "Clear")
                    }
                }
            },
            isError = email.isNotEmpty() && !isValid,
            supportingText = {
                when {
                    email.isEmpty() -> Text("We'll never share your email")
                    !isValid -> Text("Enter a valid email address")
                    else -> Text("Looks good!")
                }
            },
            singleLine = true
        )
    }
}

@Preview(showBackground = true)
@Composable
private fun OutlinedTextFieldDemoPreview() {
    RNComposeWorkbookTheme {
        OutlinedTextFieldDemo()
    }
}
```

## 8. How to Run

1. Paste into `MainActivity.kt`, fix package/theme.
2. Run, type an invalid then valid email.
3. Tap the clear icon when text is present.

## 9. Expected Output

Outlined email field with mail icon, floating label, helper text that turns error-red for invalid input, and a clear trailing icon when not empty.

## 10. Practice Task

Add a second `OutlinedTextField` for "Display name" without error logic. Compare side-by-side with filled `TextField`. Customize `shape` with `MaterialTheme.shapes.large`.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Show the email field in error state (invalid text) with red supporting text.

Suggested filename: `07-02-outlinedtextfield-basics.png`

## 13. Common Mistakes

- **Setting error without supporting text:** Users see red border but no explanation—always pair `isError` with `supportingText`.
- **Icon buttons without contentDescription:** Hurts accessibility.
- **Mixing filled and outlined inconsistently:** Pick one style per form for visual cohesion.
- **Validation on every keystroke without debounce:** Fine for simple rules; debounce async checks.

## 14. Summary

`OutlinedTextField` gives you bordered, labeled inputs out of the box—replacing most custom RN TextInput styling. Use `label`, `supportingText`, `isError`, and icon slots for polished forms with minimal code.
