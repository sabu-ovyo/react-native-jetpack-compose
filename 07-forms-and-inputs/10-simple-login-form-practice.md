# Simple Login Form Practice

## 1. Goal

Combine TextField, validation, password, and submit into one login form—the capstone practice for the forms chapter, mirroring a typical RN login screen.

## 2. Why This Matters for React Native Developers

Login is the form pattern you will build repeatedly. This lesson stitches together controlled inputs, validation, password masking, keyboard actions, loading state, and error feedback—everything from prior topics in one screen.

## 3. React Native Mental Model

```tsx
function LoginScreen() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState("");

  const handleLogin = async () => {
    if (!email.includes("@")) { setError("Invalid email"); return; }
    setLoading(true);
    await signIn(email, password);
    setLoading(false);
  };

  return (
    <View>
      <TextInput value={email} onChangeText={setEmail} />
      <TextInput secureTextEntry value={password} onChangeText={setPassword} />
      <Button title={loading ? "..." : "Sign in"} onPress={handleLogin} />
      {error ? <Text>{error}</Text> : null}
    </View>
  );
}
```

## 4. Jetpack Compose Mental Model

Same structure: form state data class, validate on submit, simulate async login with coroutine, show loading on button, inline field errors plus form-level error message.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Form state | Multiple useState or object | `LoginFormState` data class |
| Validation | Inline / Yup / Zod | Kotlin validate function |
| Password | `secureTextEntry` | `PasswordVisualTransformation` |
| Loading button | `disabled` + ActivityIndicator | `enabled = !loading` + `CircularProgressIndicator` |
| API call | async/await | `rememberCoroutineScope` + `delay` |
| Error banner | Conditional Text | `Text` with error color / Snackbar |
| Keyboard submit | `onSubmitEditing` | `ImeAction.Done` + `KeyboardActions` |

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
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Visibility
import androidx.compose.material.icons.filled.VisibilityOff
import androidx.compose.material3.Button
import androidx.compose.material3.CircularProgressIndicator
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
import androidx.compose.runtime.rememberCoroutineScope
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalFocusManager
import androidx.compose.ui.text.input.ImeAction
import androidx.compose.ui.text.input.KeyboardType
import androidx.compose.ui.text.input.PasswordVisualTransformation
import androidx.compose.ui.text.input.VisualTransformation
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme
import kotlinx.coroutines.delay
import kotlinx.coroutines.launch

data class LoginFormState(val email: String = "", val password: String = "")

data class LoginFieldErrors(val email: String? = null, val password: String? = null)

fun validateLogin(form: LoginFormState): LoginFieldErrors = LoginFieldErrors(
    email = when {
        form.email.isBlank() -> "Email required"
        !form.email.contains("@") -> "Invalid email"
        else -> null
    },
    password = when {
        form.password.isBlank() -> "Password required"
        form.password.length < 6 -> "Min 6 characters"
        else -> null
    }
)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    SimpleLoginFormDemo(modifier = Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
fun SimpleLoginFormDemo(modifier: Modifier = Modifier) {
    var form by remember { mutableStateOf(LoginFormState()) }
    var showFieldErrors by remember { mutableStateOf(false) }
    var passwordVisible by remember { mutableStateOf(false) }
    var loading by remember { mutableStateOf(false) }
    var loginError by remember { mutableStateOf<String?>(null) }
    var loginSuccess by remember { mutableStateOf(false) }

    val fieldErrors = remember(form, showFieldErrors) {
        if (showFieldErrors) validateLogin(form) else LoginFieldErrors()
    }
    val focusManager = LocalFocusManager.current
    val scope = rememberCoroutineScope()

    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text("Sign in", style = MaterialTheme.typography.headlineMedium)
        Text(
            "Workbook capstone — email, password, validation, loading",
            style = MaterialTheme.typography.bodyMedium
        )

        OutlinedTextField(
            value = form.email,
            onValueChange = {
                form = form.copy(email = it)
                loginError = null
            },
            label = { Text("Email") },
            modifier = Modifier.fillMaxWidth(),
            isError = fieldErrors.email != null,
            supportingText = { fieldErrors.email?.let { Text(it) } },
            keyboardOptions = KeyboardOptions(
                keyboardType = KeyboardType.Email,
                imeAction = ImeAction.Next
            ),
            singleLine = true
        )

        OutlinedTextField(
            value = form.password,
            onValueChange = {
                form = form.copy(password = it)
                loginError = null
            },
            label = { Text("Password") },
            modifier = Modifier.fillMaxWidth(),
            isError = fieldErrors.password != null,
            supportingText = { fieldErrors.password?.let { Text(it) } },
            visualTransformation = if (passwordVisible) VisualTransformation.None
            else PasswordVisualTransformation(),
            keyboardOptions = KeyboardOptions(
                keyboardType = KeyboardType.Password,
                imeAction = ImeAction.Done
            ),
            keyboardActions = KeyboardActions(onDone = { focusManager.clearFocus() }),
            trailingIcon = {
                IconButton(onClick = { passwordVisible = !passwordVisible }) {
                    Icon(
                        if (passwordVisible) Icons.Default.VisibilityOff else Icons.Default.Visibility,
                        contentDescription = "Toggle password"
                    )
                }
            },
            singleLine = true
        )

        loginError?.let {
            Text(it, color = MaterialTheme.colorScheme.error)
        }

        Button(
            onClick = {
                showFieldErrors = true
                val errors = validateLogin(form)
                if (errors.email != null || errors.password != null) return@Button

                scope.launch {
                    loading = true
                    loginError = null
                    delay(1500)
                    loading = false
                    if (form.email == "demo@test.com" && form.password == "secret123") {
                        loginSuccess = true
                    } else {
                        loginError = "Invalid credentials. Try demo@test.com / secret123"
                    }
                }
            },
            modifier = Modifier.fillMaxWidth(),
            enabled = !loading
        ) {
            if (loading) {
                CircularProgressIndicator(
                    modifier = Modifier.padding(4.dp),
                    strokeWidth = 2.dp
                )
            } else {
                Text("Sign in")
            }
        }

        if (loginSuccess) {
            Text("✓ Welcome back!", style = MaterialTheme.typography.titleMedium)
        }

        Text(
            "Demo: demo@test.com / secret123",
            style = MaterialTheme.typography.bodySmall
        )
    }
}

@Preview(showBackground = true)
@Composable
private fun SimpleLoginFormDemoPreview() {
    RNComposeWorkbookTheme {
        SimpleLoginFormDemo()
    }
}
```

## 8. How to Run

1. Paste into `MainActivity.kt`, fix package/theme.
2. Run, submit empty form to see validation.
3. Login with `demo@test.com` / `secret123` to see success.
4. Wrong password shows error banner.

## 9. Expected Output

Full login form with email/password validation, password toggle, loading spinner on button during fake API call, credential error or welcome message.

## 10. Practice Task

This is the main practice lesson—extend the form: add "Remember me" checkbox, forgot password link (no-op), and Snackbar on success. Replace fake delay with real Retrofit call when you reach the networking chapter.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Save two screenshots: validation errors visible, and successful login welcome message.

Suggested filenames: `07-10-login-validation.png`, `07-10-login-success.png`

## 13. Common Mistakes

- **Validating only on server response:** Client-side validation gives instant feedback.
- **Leaving button enabled while loading:** Double-submit risk—disable during load.
- **Hardcoding success without error path:** Test wrong credentials too.
- **Not clearing form-level error on type:** Clear `loginError` in `onValueChange`.

## 14. Summary

A Compose login form combines everything from this chapter: form state object, validation, password field, keyboard options, loading, and errors. The structure matches RN login screens—only the APIs differ. Use this as your template for real auth flows with ViewModel and repository next.
