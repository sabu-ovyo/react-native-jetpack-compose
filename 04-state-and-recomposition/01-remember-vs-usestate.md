# remember vs useState

## 1. Goal

Learn that `remember` in Compose is the equivalent of React's `useState` hook—it preserves state across recompositions so your UI doesn't reset on every update.

## 2. Why This Matters for React Native Developers

Without `useState`, React components re-render with fresh local variables every time. The same problem exists in Compose: without `remember`, a `var count = 0` resets on every recomposition. `remember` + `mutableStateOf` is your first state tool.

## 3. React Native Mental Model

```tsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);
  // count persists across re-renders
  return (
    <View>
      <Text>{count}</Text>
      <Button title="+" onPress={() => setCount(count + 1)} />
    </View>
  );
}
```

`useState` returns a value and setter. React preserves the value between renders.

## 4. Jetpack Compose Mental Model

```kotlin
@Composable
fun Counter() {
    var count by remember { mutableStateOf(0) }
    // count persists across recompositions
    Column {
        Text("$count")
        Button(onClick = { count++ }) { Text("+") }
    }
}
```

`remember` stores the state holder across recompositions. `mutableStateOf` makes changes trigger recomposition. The `by` delegate gives clean read/write syntax.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| State hook | `useState(initial)` | `remember { mutableStateOf(initial) }` |
| Read value | `count` | `count` (via `by` delegate) |
| Write value | `setCount(newValue)` | `count = newValue` |
| Triggers update | setState call | Assigning to mutable state |
| Survives re-render | Yes | Yes (across recomposition) |
| Without hook | Resets every render | Resets every recomposition |
| Import needed | `useState` from React | `remember`, `mutableStateOf`, `getValue`, `setValue` |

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
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Button
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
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
                    RememberVsUseStateDemo(
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@Composable
fun RememberVsUseStateDemo(modifier: Modifier = Modifier) {
    // WITH remember — state survives recomposition
    var count by remember { mutableStateOf(0) }

    // WITHOUT remember — resets every recomposition (demonstration only)
    var brokenCount = 0

    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp, Alignment.CenterVertically),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(
            text = "remember vs useState",
            style = MaterialTheme.typography.headlineSmall
        )
        Text(
            text = "remember { mutableStateOf() } = useState()",
            style = MaterialTheme.typography.bodyMedium
        )

        Text(
            text = "Count (with remember): $count",
            style = MaterialTheme.typography.displaySmall
        )
        Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
            Button(onClick = { if (count > 0) count-- }) { Text("-") }
            Button(onClick = { count++ }) { Text("+") }
        }

        Text(
            text = "Broken count (no remember): $brokenCount",
            style = MaterialTheme.typography.titleMedium,
            color = MaterialTheme.colorScheme.error
        )
        Button(onClick = { brokenCount++ }) {
            Text("Increment Broken (always shows 0)")
        }
        Text(
            text = "The broken counter resets because there is no remember.",
            style = MaterialTheme.typography.bodySmall,
            color = MaterialTheme.colorScheme.onSurfaceVariant
        )
    }
}

@Preview(showBackground = true)
@Composable
private fun RememberVsUseStateDemoPreview() {
    RNComposeWorkbookTheme {
        RememberVsUseStateDemo()
    }
}
```

## 8. How to Run

1. Replace `MainActivity.kt` with the code above.
2. Fix package and theme import.
3. Run on emulator or device.

## 9. Expected Output

Two counters on screen. The top counter (with `remember`) increments and decrements normally. The bottom "broken" counter always shows `0` no matter how many times you tap—demonstrating what happens without `remember`.

## 10. Practice Task

Add a `TextField` below the working counter bound to a `remember { mutableStateOf("") }` name variable. Display `"Hello, {name}!"` when the field is not empty.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified code here.
```

### What I Changed

- 

## 12. Screenshot Proof

Screenshot showing the working counter at a non-zero value and the broken counter at 0.

Suggested filename: `04-01-remember-vs-usestate.png`

## 13. Common Mistakes

- **Forgetting `remember`:** State resets on every recomposition.
- **Forgetting `getValue`/`setValue` imports:** Required for the `by` delegate syntax.
- **Using `remember` without `mutableStateOf`:** Plain `remember { 0 }` won't trigger recomposition on change.
- **Creating state outside composables:** State must be declared inside `@Composable` functions.

## 14. Summary

`remember { mutableStateOf(initial) }` is Compose's `useState`. It preserves state across recompositions and triggers UI updates when the value changes. Never manage UI state with plain `var` inside a composable—it will reset every time.
