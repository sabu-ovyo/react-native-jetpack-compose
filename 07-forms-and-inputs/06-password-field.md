# Password Field

## 1. Goal

Build a password input with visibility toggle—mapping React Native's `secureTextEntry` to Compose `PasswordVisualTransformation` and `VisualTransformation`.

## 2. Why This Matters for React Native Developers

Every login form needs masked input and a show/hide toggle. RN uses `secureTextEntry` plus an eye icon button; Compose uses `visualTransformation` switching between `PasswordVisualTransformation()` and `VisualTransformation.None`.

## 3. React Native Mental Model

```tsx
const [secure, setSecure] = useState(true);

<View style={{ flexDirection: "row" }}>
  <TextInput
    secureTextEntry={secure}
    value={password}
    onChangeText={setPassword}
  />
  <TouchableOpacity onPress={() => setSecure(!secure)}>
    <Text>{secure ? "Show" : "Hide"}</Text>
  </TouchableOpacity>
</View>
```

## 4. Jetpack Compose Mental Model

```kotlin
var passwordVisible by remember { mutableStateOf(false) }

OutlinedTextField(
    value = password,
    visualTransformation = if (passwordVisible) VisualTransformation.None
                           else PasswordVisualTransformation(),
    trailingIcon = {
        IconButton(onClick = { passwordVisible = !passwordVisible }) {
            Icon(if (passwordVisible) VisibilityOff else Visibility, ...)
        }
    }
)
```

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Hide characters | `secureTextEntry` | `PasswordVisualTransformation()` |
| Show/hide toggle | State + button | State + `trailingIcon` |
| Mask character | Platform default (•) | `PasswordVisualTransformation` (•) |
| Toggle action | Flip boolean | Flip `passwordVisible` |
| Autofill hint | `textContentType="password"` | `KeyboardOptions` + platform autofill |
| Copy/paste | Platform default | Same—consider disabling for high security |

## 6. Code Practice Setup

- **File:** Replace `MainActivity.kt` in your local Compose project.
- **Package:** `com.example.rncomposeworkbook`.
- **Dependencies:** Material 3 Compose template (includes material icons extended or use default icons).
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
import androidx.compose.foundation.text.KeyboardOptions
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Visibility
import androidx.compose.material.icons.filled.VisibilityOff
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
import androidx.compose.ui.text.input.ImeAction
import androidx.compose.ui.text.input.KeyboardType
import androidx.compose.ui.text.input.PasswordVisualTransformation
import androidx.compose.ui.text.input.VisualTransformation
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
                    PasswordFieldDemo(modifier = Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
fun PasswordFieldDemo(modifier: Modifier = Modifier) {
    var password by remember { mutableStateOf("") }
    var confirm by remember { mutableStateOf("") }
    var passwordVisible by remember { mutableStateOf(false) }

    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        Text("Password Field", style = MaterialTheme.typography.headlineSmall)
        Text(
            "secureTextEntry → PasswordVisualTransformation",
            style = MaterialTheme.typography.bodyMedium
        )

        OutlinedTextField(
            value = password,
            onValueChange = { password = it },
            label = { Text("Password") },
            modifier = Modifier.fillMaxWidth(),
            singleLine = true,
            visualTransformation = if (passwordVisible) VisualTransformation.None
            else PasswordVisualTransformation(),
            keyboardOptions = KeyboardOptions(
                keyboardType = KeyboardType.Password,
                imeAction = ImeAction.Next
            ),
            trailingIcon = {
                IconButton(onClick = { passwordVisible = !passwordVisible }) {
                    Icon(
                        imageVector = if (passwordVisible) Icons.Default.VisibilityOff
                        else Icons.Default.Visibility,
                        contentDescription = if (passwordVisible) "Hide password"
                        else "Show password"
                    )
                }
            }
        )
        OutlinedTextField(
            value = confirm,
            onValueChange = { confirm = it },
            label = { Text("Confirm password") },
            modifier = Modifier.fillMaxWidth(),
            singleLine = true,
            visualTransformation = PasswordVisualTransformation(),
            isError = confirm.isNotEmpty() && confirm != password,
            supportingText = {
                if (confirm.isNotEmpty() && confirm != password) {
                    Text("Passwords do not match")
                }
            }
        )
        Text(
            text = "Strength: ${passwordStrengthLabel(password)}",
            style = MaterialTheme.typography.labelLarge
        )
    }
}

private fun passwordStrengthLabel(password: String): String = when {
    password.length < 6 -> "Weak"
    password.length < 10 -> "Medium"
    else -> "Strong"
}

@Preview(showBackground = true)
@Composable
private fun PasswordFieldDemoPreview() {
    RNComposeWorkbookTheme {
        PasswordFieldDemo()
    }
}
```

## 8. How to Run

1. Paste into `MainActivity.kt`, fix package/theme.
2. Type a password, toggle visibility with the eye icon.
3. Mismatch confirm field to see error state.

## 9. Expected Output

Password field with visibility toggle, masked confirm field, strength label, and mismatch error on confirm when texts differ.

## 10. Practice Task

Give confirm field its own visibility toggle. Disable paste on password (advanced—optional). Add minimum length validation to password field matching validation lesson.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Show password field with visibility on (plain text visible) and strength label.

Suggested filename: `07-06-password-field.png`

## 13. Common Mistakes

- **Using KeyboardType.Text for passwords:** Use `KeyboardType.Password` for proper IME.
- **Toggling visibility without changing VisualTransformation:** Icon changes but text stays masked.
- **Missing contentDescription on eye icon:** Screen readers can't describe the button.
- **Logging password in debug:** Never log sensitive field values.

## 14. Summary

Password inputs use `PasswordVisualTransformation()` instead of RN's `secureTextEntry`. Toggle visibility by swapping to `VisualTransformation.None` and wire a trailing eye icon. Pair with confirm-field matching for sign-up flows.
