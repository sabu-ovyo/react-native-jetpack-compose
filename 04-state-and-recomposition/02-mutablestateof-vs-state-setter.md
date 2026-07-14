# mutableStateOf vs State Setter

## 1. Goal

Understand how `mutableStateOf` creates observable state in Compose—analogous to what happens inside `useState`—and learn different ways to read and write state values.

## 2. Why This Matters for React Native Developers

In React, `useState` hides the observable mechanism. In Compose, you see it explicitly: `mutableStateOf` wraps a value so Compose knows when to recompose. Understanding this helps you debug state issues and choose the right state holder.

## 3. React Native Mental Model

```tsx
const [name, setName] = useState("");

// Read
console.log(name);

// Write — must use setter
setName("Alex");

// Functional update
setCount(prev => prev + 1);
```

You never mutate state directly—you always call the setter function.

## 4. Jetpack Compose Mental Model

```kotlin
// Option 1: Delegate syntax (most common)
var name by remember { mutableStateOf("") }
name = "Alex"  // direct assignment triggers recomposition

// Option 2: Explicit State object
val countState = remember { mutableStateOf(0) }
countState.value           // read
countState.value = 5       // write
countState.value++         // mutate
```

`mutableStateOf` returns a `MutableState<T>`. Assigning to `.value` (or using `by`) notifies Compose to recompose.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| State creation | `useState(0)` | `mutableStateOf(0)` |
| Observable wrapper | Hidden inside useState | Explicit `MutableState<T>` |
| Read | `count` | `count` or `countState.value` |
| Write | `setCount(5)` | `count = 5` or `countState.value = 5` |
| Functional update | `setCount(c => c + 1)` | `count++` or `countState.value++` |
| Triggers re-render | setState call | `.value` assignment |
| Type | Inferred from initial value | Explicit or inferred generic |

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
                    MutableStateOfDemo(
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@Composable
fun MutableStateOfDemo(modifier: Modifier = Modifier) {
    // Delegate syntax — like useState destructuring
    var name by remember { mutableStateOf("") }

    // Explicit State object — shows the .value API
    val counterState = remember { mutableStateOf(0) }

    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp)
    ) {
        Text(
            text = "mutableStateOf vs State Setter",
            style = MaterialTheme.typography.headlineSmall
        )
        Text(
            text = "Two ways to hold state — both use mutableStateOf under the hood.",
            style = MaterialTheme.typography.bodyMedium
        )

        Text("Delegate syntax (var ... by):", style = MaterialTheme.typography.titleMedium)
        OutlinedTextField(
            value = name,
            onValueChange = { name = it },
            label = { Text("Your name") },
            modifier = Modifier.fillMaxWidth()
        )
        if (name.isNotBlank()) {
            Text("Hello, $name!", style = MaterialTheme.typography.titleLarge)
        }

        Text("Explicit .value syntax:", style = MaterialTheme.typography.titleMedium)
        Text(
            text = "Counter: ${counterState.value}",
            style = MaterialTheme.typography.displaySmall
        )
        Button(onClick = { counterState.value++ }) {
            Text("Increment (.value++)")
        }
        Button(onClick = { counterState.value = 0 }) {
            Text("Reset (.value = 0)")
        }
    }
}

@Preview(showBackground = true)
@Composable
private fun MutableStateOfDemoPreview() {
    RNComposeWorkbookTheme {
        MutableStateOfDemo()
    }
}
```

## 8. How to Run

1. Replace `MainActivity.kt` with the code above.
2. Fix package and theme import.
3. Run on emulator or device.

## 9. Expected Output

A screen with a name text field that shows a greeting when filled, and a counter with increment/reset buttons. Both demonstrate different `mutableStateOf` access patterns updating the UI in real time.

## 10. Practice Task

Add a `Switch` toggling a `isDarkPreview: Boolean` state using explicit `.value` syntax. Show `"Dark mode preview: ON/OFF"` text that updates with the switch.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified code here.
```

### What I Changed

- 

## 12. Screenshot Proof

Screenshot with a name entered in the text field and counter above zero.

Suggested filename: `04-02-mutablestateof-vs-state-setter.png`

## 13. Common Mistakes

- **Mutating data class fields directly:** `state.value.name = "x"` won't trigger recomposition—replace the whole object.
- **Reading `.value` in delegate syntax unnecessarily:** With `by`, just use the variable name.
- **Using `mutableStateOf` outside `remember`:** Creates new state every recomposition.
- **Forgetting recomposition scope:** Only composables reading the state will recompose, not the entire app.

## 14. Summary

`mutableStateOf` is the observable state primitive in Compose—what `useState` wraps internally in React. Use `var x by remember { mutableStateOf() }` for clean syntax, or `.value` for explicit access. Any assignment triggers recomposition of reading composables.
