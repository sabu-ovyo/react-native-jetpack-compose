# Form State Management

## 1. Goal

Manage multiple form fields with a single UI state object—the Compose equivalent of grouping RN form state in one object or custom hook.

## 2. Why This Matters for React Native Developers

Individual `useState` calls per field devolve into prop drilling and inconsistent resets. RN apps often use `{ email, password }` state or `useReducer`; Compose uses a `data class` + single `mutableStateOf` or ViewModel later.

## 3. React Native Mental Model

```tsx
const [form, setForm] = useState({ email: "", password: "" });

const update = (key: string, value: string) =>
  setForm((prev) => ({ ...prev, [key]: value }));

<TextInput
  value={form.email}
  onChangeText={(v) => update("email", v)}
/>
```

## 4. Jetpack Compose Mental Model

```kotlin
data class LoginFormState(val email: String = "", val password: String = "")

var form by remember { mutableStateOf(LoginFormState()) }

OutlinedTextField(
    value = form.email,
    onValueChange = { form = form.copy(email = it) }
)
```

Immutable `copy()` updates keep recomposition predictable.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Multi-field state | Object in `useState` | `data class` + `mutableStateOf` |
| Partial update | Spread `{ ...prev, key: val }` | `form.copy(field = value)` |
| Reset form | `setForm(initial)` | `form = LoginFormState()` |
| Derived validity | `useMemo` | `remember(form) { validate(form) }` |
| Submit handler | Reads form object | Reads same form object |
| Scale-up | Custom hook / Formik | ViewModel + `StateFlow` |
| Event callback | `(field, value)` | `(LoginFormState) -> Unit` or copy per field |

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
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme

data class ProfileFormState(
    val fullName: String = "",
    val bio: String = "",
    val website: String = ""
)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    FormStateDemo(modifier = Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
fun FormStateDemo(modifier: Modifier = Modifier) {
    var form by remember { mutableStateOf(ProfileFormState()) }
    var submitted by remember { mutableStateOf<ProfileFormState?>(null) }

    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        Text("Form State Management", style = MaterialTheme.typography.headlineSmall)
        Text(
            "One data class holds all fields — update with copy().",
            style = MaterialTheme.typography.bodyMedium
        )

        OutlinedTextField(
            value = form.fullName,
            onValueChange = { form = form.copy(fullName = it) },
            label = { Text("Full name") },
            modifier = Modifier.fillMaxWidth(),
            singleLine = true
        )
        OutlinedTextField(
            value = form.bio,
            onValueChange = { form = form.copy(bio = it) },
            label = { Text("Bio") },
            modifier = Modifier.fillMaxWidth(),
            minLines = 2
        )
        OutlinedTextField(
            value = form.website,
            onValueChange = { form = form.copy(website = it) },
            label = { Text("Website") },
            modifier = Modifier.fillMaxWidth(),
            singleLine = true
        )

        androidx.compose.foundation.layout.Row(
            horizontalArrangement = Arrangement.spacedBy(8.dp)
        ) {
            Button(onClick = { submitted = form }) {
                Text("Submit")
            }
            Button(onClick = {
                form = ProfileFormState()
                submitted = null
            }) {
                Text("Reset")
            }
        }

        submitted?.let { saved ->
            Text("Submitted:", style = MaterialTheme.typography.titleSmall)
            Text("Name: ${saved.fullName}")
            Text("Bio: ${saved.bio}")
            Text("Site: ${saved.website}")
        }
    }
}

@Preview(showBackground = true)
@Composable
private fun FormStateDemoPreview() {
    RNComposeWorkbookTheme {
        FormStateDemo()
    }
}
```

## 8. How to Run

1. Paste into `MainActivity.kt`, fix package/theme.
2. Fill all fields, tap **Submit**, then **Reset**.

## 9. Expected Output

Three outlined fields bound to one form state. Submit shows a summary below; Reset clears fields and summary.

## 10. Practice Task

Add `remember(form) { form.fullName.isNotBlank() }` to enable Submit only when name is filled. Move form state to a `@Composable` helper that accepts `form` and `onFormChange: (ProfileFormState) -> Unit`.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Show filled form with submitted summary visible below the buttons.

Suggested filename: `07-03-form-state-management.png`

## 13. Common Mistakes

- **Mutating data class fields directly:** `form.email = x` won't trigger recomposition—use `copy`.
- **Separate state per field at scale:** Works for 2 fields, messy for 10—consolidate early.
- **Storing derived validation in state:** Compute validation from form state instead.
- **Resetting without clearing errors:** Reset should restore initial form + error flags together.

## 14. Summary

Group form fields in a `data class` and one `mutableStateOf`, updating with `copy()`—the Kotlin idiom for RN's spread-update pattern. Submit and reset become trivial, and the same shape lifts cleanly into a ViewModel later.
