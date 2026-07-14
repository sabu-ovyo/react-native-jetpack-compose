# Basic Validation

## 1. Goal

Validate form fields and show inline errors—the Compose equivalent of RN form validation with helper text and disabled submit buttons.

## 2. Why This Matters for React Native Developers

Validation logic is universal: required fields, min length, email format. In RN you compute `errors` object and pass to inputs; Compose uses the same pattern with `remember(form) { validate(form) }` and `isError` on fields.

## 3. React Native Mental Model

```tsx
const errors = {
  email: !email.includes("@") ? "Invalid email" : "",
  password: password.length < 6 ? "Min 6 chars" : "",
};

<TextInput value={email} />
{errors.email ? <Text style={{ color: "red" }}>{errors.email}</Text> : null}

<Button disabled={!!errors.email || !!errors.password} title="Sign in" />
```

## 4. Jetpack Compose Mental Model

```kotlin
val errors = remember(form) { validateForm(form) }

OutlinedTextField(
    value = form.email,
    isError = errors.email != null,
    supportingText = { errors.email?.let { Text(it) } }
)

Button(onClick = { }, enabled = errors.isEmpty())
```

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Validation timing | onChange / onBlur | `remember` on state change |
| Error message | Conditional Text below | `supportingText` slot |
| Error styling | Red border manual | `isError = true` |
| Submit guard | `disabled={hasErrors}` | `enabled = errors.isEmpty()` |
| Touch validation | `onBlur` handler | Validate on submit or always |
| Error model | Map/object of strings | `Map<Field, String>` or sealed errors |
| Async validation | API call + loading | `LaunchedEffect` + coroutine |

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
import androidx.compose.foundation.text.KeyboardOptions
import androidx.compose.material3.Button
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
import androidx.compose.ui.text.input.KeyboardType
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme

data class SignUpForm(val email: String = "", val password: String = "")

data class FormErrors(val email: String? = null, val password: String? = null) {
    val hasErrors: Boolean get() = email != null || password != null
}

fun validateSignUp(form: SignUpForm): FormErrors {
    val emailError = when {
        form.email.isBlank() -> "Email is required"
        !form.email.contains("@") -> "Invalid email format"
        else -> null
    }
    val passwordError = when {
        form.password.isBlank() -> "Password is required"
        form.password.length < 6 -> "Password must be at least 6 characters"
        else -> null
    }
    return FormErrors(email = emailError, password = passwordError)
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    BasicValidationDemo(modifier = Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
fun BasicValidationDemo(modifier: Modifier = Modifier) {
    var form by remember { mutableStateOf(SignUpForm()) }
    var showErrors by remember { mutableStateOf(false) }
    val errors = remember(form, showErrors) {
        if (showErrors) validateSignUp(form) else FormErrors()
    }

    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        Text("Basic Validation", style = MaterialTheme.typography.headlineSmall)
        Text(
            "Errors appear after Submit — or toggle live validation below.",
            style = MaterialTheme.typography.bodyMedium
        )

        OutlinedTextField(
            value = form.email,
            onValueChange = { form = form.copy(email = it) },
            label = { Text("Email") },
            modifier = Modifier.fillMaxWidth(),
            isError = errors.email != null,
            supportingText = { errors.email?.let { Text(it) } },
            keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Email),
            singleLine = true
        )
        OutlinedTextField(
            value = form.password,
            onValueChange = { form = form.copy(password = it) },
            label = { Text("Password") },
            modifier = Modifier.fillMaxWidth(),
            isError = errors.password != null,
            supportingText = { errors.password?.let { Text(it) } },
            singleLine = true
        )

        Button(
            onClick = {
                showErrors = true
                if (!validateSignUp(form).hasErrors) {
                    // success path
                }
            },
            modifier = Modifier.fillMaxWidth(),
            enabled = showErrors.not() || !errors.hasErrors || form.email.isNotBlank()
        ) {
            Text("Create account")
        }

        if (showErrors && !errors.hasErrors) {
            Text("✓ Form is valid!", style = MaterialTheme.typography.titleMedium)
        }
    }
}

@Preview(showBackground = true)
@Composable
private fun BasicValidationDemoPreview() {
    RNComposeWorkbookTheme {
        BasicValidationDemo()
    }
}
```

## 8. How to Run

1. Paste into `MainActivity.kt`, fix package/theme.
2. Tap **Create account** with empty fields—errors appear.
3. Fix fields until valid message shows.

## 9. Expected Output

Email and password fields show inline errors after submit attempt. Valid input clears errors and displays success text.

## 10. Practice Task

Add live validation mode toggled by checkbox. Add confirm-password field with match validation. Extract `validateSignUp` to a standalone function file mentally—keep in MainActivity for workbook.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Capture form with multiple validation errors visible after submit.

Suggested filename: `07-04-basic-validation.png`

## 13. Common Mistakes

- **Showing errors before user interaction:** Gate with `showErrors` flag or field-touched tracking.
- **Validating in composable body without remember:** Re-runs every recomposition unnecessarily—use `remember(form)`.
- **Enabling submit only on valid but never setting showErrors:** User gets no feedback—validate on submit click.
- **Password rules only in button onClick:** Duplicate logic—centralize in one validate function.

## 14. Summary

Validation in Compose mirrors RN: pure validate function, error object, conditional `isError` and `supportingText`, guard submit with `enabled`. Use `remember` to derive errors from form state and a flag for when to display them.
