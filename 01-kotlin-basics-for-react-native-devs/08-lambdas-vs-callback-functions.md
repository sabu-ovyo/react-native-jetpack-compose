# Lambdas vs Callback Functions

## 1. Goal

Pass behavior with Kotlin lambdas—event handlers, higher-order functions, and trailing lambda syntax—and map them to callback props and inline functions in React Native.

## 2. Why This Matters for React Native Developers

Almost every Compose interaction is a lambda: `onClick`, `onValueChange`, `items { }`. RN uses `onPress={() => ...}`. Kotlin’s trailing lambda rules and `it` shorthand differ enough to trip you up if you skip deliberate practice.

## 3. React Native Mental Model

```typescript
type Props = {
  onSave: (text: string) => void;
};

function runTwice(action: () => void) {
  action();
  action();
}

<Button title="Save" onPress={() => onSave("hi")} />
```

Callbacks are first-class; arrow functions capture scope.

## 4. Jetpack Compose Mental Model

```kotlin
fun runTwice(action: () -> Unit) {
    action()
    action()
}

Button(onClick = { onSave("hi") }) { Text("Save") }

// Trailing lambda
Column {
    Text("Child")
}

// Single param shorthand
list.filter { it.length > 2 }
```

- `(String) -> Unit` = function type
- Last lambda parameter can move outside `()`
- `it` = implicit name for single-parameter lambda

## 5. React Native vs Jetpack Compose Comparison

| Pattern | React Native | Kotlin / Compose |
|---------|--------------|------------------|
| No-arg handler | `() => void` | `() -> Unit` |
| With arg | `(id: string) => void` | `(String) -> Unit` |
| Inline handler | `onPress={() => ...}` | `onClick = { ... }` |
| Pass reference | `onPress={handlePress}` | `onClick = ::handlePress` or `onClick = handlePress` |
| HOF | `items.map(x => ...)` | `items.map { ... }` |
| Implicit param | `(x) => x.name` | `{ it.name }` |
| Children | `<View>{children}</View>` | trailing `{ content() }` lambda |

## 6. Code Practice Setup

Workbook project; Section 7.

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
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RnComposeWorkbookTheme

fun runTwice(action: () -> Unit) {
    action()
    action()
}

fun formatItems(items: List<String>, transform: (String) -> String): List<String> =
    items.map(transform)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RnComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    LambdasScreen(Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
private fun LambdasScreen(modifier: Modifier = Modifier) {
    var log by remember { mutableStateOf("Ready") }
    val tags = listOf("rn", "compose")

    Column(
        modifier = modifier.padding(24.dp).fillMaxSize(),
        verticalArrangement = Arrangement.spacedBy(10.dp)
    ) {
        Text("Lambdas", style = MaterialTheme.typography.headlineMedium)
        Text("Log: $log")
        Text("Upper: ${formatItems(tags) { it.uppercase() }.joinToString()}")
        Button(onClick = {
            runTwice { log = "Tapped twice!" }
        }) { Text("runTwice { }") }
        Button(onClick = { log = "Single tap" }) { Text("Single callback") }
    }
}
```

## 8. How to Run

Run ▶; test both buttons and read uppercased tags line.

## 9. Expected Output

- **Upper:** RN, COMPOSE (or similar uppercase join)
- **runTwice** sets log to "Tapped twice!"
- **Single** sets "Single tap"

## 10. Practice Task

1. Add `fun onSave: (String) -> Unit` usage: button sets `log = saved` via lambda param.
2. Rewrite `formatItems` call using explicit param: `{ item -> item.uppercase() }`.
3. Add `Button` using method reference if you extract `fun reset()` — `onClick = ::reset` or `{ reset() }`.
4. Screenshot after runTwice; Section 11.

## 11. Practice Area

### My Practiced Code

```kotlin


```

### What I Changed

- 
- 
- 

## 12. Screenshot Proof

**Filename:** `01-kotlin-basics-for-react-native-devs-08-lambdas-vs-callback-functions.png`

## 13. Common Mistakes

- **Extra `{ }` layers** — `onClick = { { } }` double wrapping.
- **Using `return` inside lambda incorrectly** — use `return@Button` for local return.
- **Capturing unstable values** — in Compose, follow state APIs; raw var capture causes stale UI (use `remember`).
- **Confusing `()` vs `{}`** — `onClick = onSave()` invokes immediately; pass lambda.
- **Wrong arity for `it`** — only one param; multi-param needs names.

## 14. Summary

Lambdas are callback props in Kotlin form. Trailing syntax in `Column { }` and `onClick = { }` is the Compose equivalent of JSX children and `onPress` handlers—practice until `{ }` feels as natural as `() =>`.
