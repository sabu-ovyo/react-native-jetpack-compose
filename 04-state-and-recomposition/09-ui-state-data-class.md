# UI State Data Class

## 1. Goal

Learn to group related UI state into a Kotlin `data class`—similar to combining multiple `useState` calls into a single state object in React—and update it immutably for predictable recomposition.

## 2. Why This Matters for React Native Developers

When a component has many related state fields (loading, error, data), managing them as separate `useState` calls gets messy. A single state object with immutable updates is cleaner—the same pattern applies in Compose with a `data class` and `copy()`.

## 3. React Native Mental Model

```tsx
type FormState = {
  email: string;
  password: string;
  isSubmitting: boolean;
  error: string | null;
};

function LoginForm() {
  const [state, setState] = useState<FormState>({
    email: "",
    password: "",
    isSubmitting: false,
    error: null,
  });

  const updateEmail = (email: string) =>
    setState(prev => ({ ...prev, email, error: null }));
}
```

Single state object, spread to update immutably.

## 4. Jetpack Compose Mental Model

```kotlin
data class LoginUiState(
    val email: String = "",
    val password: String = "",
    val isSubmitting: Boolean = false,
    val error: String? = null
)

@Composable
fun LoginForm() {
    var state by remember { mutableStateOf(LoginUiState()) }

    fun updateEmail(email: String) {
        state = state.copy(email = email, error = null)
    }
}
```

Kotlin `data class.copy()` replaces the spread operator. Replace the entire state object to trigger recomposition.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Grouped state | TypeScript interface + useState | Kotlin data class + mutableStateOf |
| Immutable update | `{ ...prev, field: value }` | `state.copy(field = value)` |
| Default values | In initial useState arg | In data class constructor |
| Read fields | `state.email` | `state.email` |
| Partial update | Spread operator | Named `copy()` parameters |
| Derived values | Computed from state object | Computed from state object |
| Sealed classes | Discriminated unions | Sealed classes (advanced topic) |

## 6. Code Practice Setup

- **File:** Replace entire `MainActivity.kt`.
- **Package:** `com.example.rncomposeworkbook`.
- **Action:** Paste Section 7, fix package/theme, click **Run**.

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
import androidx.compose.material3.Button
import androidx.compose.material3.CircularProgressIndicator
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.rememberCoroutineScope
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.text.input.PasswordVisualTransformation
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme
import kotlinx.coroutines.delay
import kotlinx.coroutines.launch

data class LoginUiState(
    val email: String = "",
    val password: String = "",
    val isSubmitting: Boolean = false,
    val error: String? = null,
    val isSuccess: Boolean = false
) {
    val isValid: Boolean
        get() = email.contains("@") && password.length >= 4
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    UiStateDataClassDemo(
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@Composable
fun LoginForm(
    state: LoginUiState,
    onEmailChange: (String) -> Unit,
    onPasswordChange: (String) -> Unit,
    onSubmit: () -> Unit,
    modifier: Modifier = Modifier
) {
    Column(
        modifier = modifier,
        verticalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        OutlinedTextField(
            value = state.email,
            onValueChange = onEmailChange,
            label = { Text("Email") },
            modifier = Modifier.fillMaxWidth(),
            isError = state.error != null && state.email.isBlank()
        )
        OutlinedTextField(
            value = state.password,
            onValueChange = onPasswordChange,
            label = { Text("Password") },
            modifier = Modifier.fillMaxWidth(),
            visualTransformation = PasswordVisualTransformation()
        )
        state.error?.let {
            Text(it, color = MaterialTheme.colorScheme.error, style = MaterialTheme.typography.bodySmall)
        }
        Button(
            onClick = onSubmit,
            enabled = state.isValid && !state.isSubmitting,
            modifier = Modifier.fillMaxWidth()
        ) {
            if (state.isSubmitting) {
                CircularProgressIndicator()
            } else {
                Text("Sign In")
            }
        }
    }
}

@Composable
fun UiStateDataClassDemo(modifier: Modifier = Modifier) {
    var uiState by remember { mutableStateOf(LoginUiState()) }
    val scope = rememberCoroutineScope()

    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp)
    ) {
        Text(
            text = "UI State Data Class",
            style = MaterialTheme.typography.headlineSmall
        )
        Text(
            text = "All form state in one LoginUiState data class.",
            style = MaterialTheme.typography.bodyMedium
        )

        if (uiState.isSuccess) {
            Text(
                text = "✓ Logged in as ${uiState.email}",
                style = MaterialTheme.typography.headlineMedium,
                color = MaterialTheme.colorScheme.primary
            )
        } else {
            LoginForm(
                state = uiState,
                onEmailChange = { uiState = uiState.copy(email = it, error = null) },
                onPasswordChange = { uiState = uiState.copy(password = it, error = null) },
                onSubmit = {
                    scope.launch {
                        uiState = uiState.copy(isSubmitting = true, error = null)
                        delay(1500)
                        uiState = if (uiState.email == "fail@test.com") {
                            uiState.copy(isSubmitting = false, error = "Invalid credentials")
                        } else {
                            uiState.copy(isSubmitting = false, isSuccess = true)
                        }
                    }
                }
            )
        }

        Text(
            text = "Valid: ${uiState.isValid} | Submitting: ${uiState.isSubmitting}",
            style = MaterialTheme.typography.labelSmall,
            color = MaterialTheme.colorScheme.onSurfaceVariant
        )
    }
}

@Preview(showBackground = true)
@Composable
private fun UiStateDataClassDemoPreview() {
    RNComposeWorkbookTheme {
        UiStateDataClassDemo()
    }
}
```

## 8. How to Run

1. Replace `MainActivity.kt` with the code above.
2. Fix package and theme import.
3. Run on emulator or device.

## 9. Expected Output

A login form with email and password fields. Submit is disabled until email contains `@` and password is 4+ chars. Submitting shows a spinner for 1.5s, then success message. Entering `fail@test.com` shows an error instead.

## 10. Practice Task

Add a `showPassword: Boolean` field to `LoginUiState` and a toggle button to show/hide the password field text. Update via `copy()`.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified code here.
```

### What I Changed

- 

## 12. Screenshot Proof

Screenshot showing the form filled in or the success state after login.

Suggested filename: `04-09-ui-state-data-class.png`

## 13. Common Mistakes

- **Mutating data class fields:** `state.email = "x"` won't trigger recomposition—use `copy()`.
- **Too many fields in one class:** Split into domain-specific state classes when they grow large.
- **Derived properties that mutate:** Keep computed properties (`isValid`) as read-only getters.
- **Forgetting to reset error on input change:** Always clear errors in the same `copy()` call.

## 14. Summary

Group related UI state in a Kotlin `data class` and update immutably with `copy()`. This mirrors React's single-state-object pattern and keeps Compose forms, loading states, and error handling organized and predictable.
