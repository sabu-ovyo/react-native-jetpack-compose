# Common Compose Errors

## 1. Goal

Diagnose frequent Jetpack Compose mistakes—missing imports, `@Composable` context, state hoisting, modifier order—and fix them with compiler hints and a small `MainActivity` demo.

## 2. Why This Matters for React Native Developers

Compose errors like “@Composable invocations can only happen from the context of a @Composable function” mirror calling hooks outside components. Understanding Compose rules speeds migration from JSX + hooks mental models.

## 3. React Native Mental Model

```javascript
// Invalid: hook outside component
const [x, setX] = useState(0);

function Screen() {
  return <Text>{x}</Text>;
}
```

## 4. Jetpack Compose Mental Model

```kotlin
// Invalid: Composable call outside @Composable
val text = Text("Hi")

@Composable
fun Screen() {
    Text("Hi") // OK
}
```

## 5. React Native vs Jetpack Compose Comparison

| RN error pattern | Compose equivalent |
|------------------|-------------------|
| Hooks rules violation | @Composable context violation |
| Key warning in lists | Missing `key` in `items()` |
| Text strings outside `<Text>` | Raw string not allowed in Column without Text |
| Style array confusion | Modifier order matters |

## 6. Code Practice Setup

Use Android Studio Compose error messages. Demo file shows correct structure.

## 7. Copy-Paste Working Code

**`MainActivity.kt`:**

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                ComposeErrorsDemo()
            }
        }
    }
}

@Composable
fun ComposeErrorsDemo() {
    // State hoisted correctly
    var clicks by remember { mutableStateOf(0) }

    Column(
        Modifier
            .fillMaxSize()
            .padding(24.dp) // padding before fillMaxSize would behave differently
    ) {
        Text("Common Compose Errors")
        Text("Clicks: $clicks")
        // WRONG elsewhere: Button(onClick = { clicks++ }) outside @Composable
        androidx.compose.material3.Button(onClick = { clicks++ }) {
            Text("Increment")
        }
    }
}
```

**Common errors cheat sheet:**

| Error | Fix |
|-------|-----|
| Composable invocations... | Only call Composables from other Composables |
| Unresolved reference: collectAsState | Add `androidx.compose.runtime:runtime-livedata` or use `collectAsState` from runtime + lifecycle compose |
| @Preview not showing | Add `@Preview(showBackground = true)` + design dependency |
| Type mismatch: Modifier | Chain modifiers with correct import |

## 8. How to Run

Run demo; in practice, break `ComposeErrorsDemo` intentionally (e.g., call `Text` in `onCreate` body) and read error.

## 9. Expected Output

Working counter button; compiler errors when you violate rules in practice copies.

## 10. Practice Task

1. Trigger preview error by removing theme—fix per lesson 08.
2. Move state down then up—observe prop drilling vs hoisting.
3. List RN hooks rules vs Composable rules side by side.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot IDE error tooltip + fixed compiling code.

Save as: `screenshots/12-debugging/03-compose-errors.png`

## 13. Common Mistakes

- **Creating state in child without `remember`** — resets every recomposition.
- **Wrong modifier order** — `padding().fillMaxSize()` ≠ `fillMaxSize().padding()`.
- **Using `context` in composable without `LocalContext`** — use composition locals.
- **Heavy work in composable body** — move to `LaunchedEffect` / ViewModel.

## 14. Summary

Compose compiler enforces UI function rules similar to React hooks rules. Keep Composables pure, hoist state, chain Modifiers deliberately, and read error text literally—fixes are usually structural, not magical.
