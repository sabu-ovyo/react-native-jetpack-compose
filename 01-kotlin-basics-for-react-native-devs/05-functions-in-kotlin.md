# Functions in Kotlin

## 1. Goal

Write Kotlin functions with parameters, default arguments, named arguments, and single-expression syntax—mapping cleanly from TypeScript functions and arrow functions used in React Native components.

## 2. Why This Matters for React Native Developers

Compose is functions all the way down: `@Composable fun`, `onClick = { }`, `items.forEach { }`. RN uses `function` and `() =>`; Kotlin uses `fun` and lambdas. Default and named args reduce overload sprawl you might know from optional props in TS.

## 3. React Native Mental Model

```typescript
function add(a: number, b: number = 1): number {
  return a + b;
}

const greet = (name: string) => `Hi ${name}`;

<Button title="Go" onPress={() => navigate('Home')} />
```

## 4. Jetpack Compose Mental Model

```kotlin
fun add(a: Int, b: Int = 1): Int = a + b

fun greet(name: String) = "Hi $name"

Button(onClick = { navigate("Home") }) { Text("Go") }
```

- Top-level `fun` (no class required)
- `Unit` return = no value (like `void`)
- Trailing lambda convention: last lambda param can sit outside parentheses

## 5. React Native vs Jetpack Compose Comparison

| Feature | TypeScript | Kotlin |
|---------|------------|--------|
| Declaration | `function f()` | `fun f()` |
| Arrow | `const f = () =>` | `{ }` lambda or `fun f() =` |
| Default args | `b = 1` | `b: Int = 1` |
| Named args | object destructuring | `greet(name = "Sam")` |
| Single expression | implicit return in arrow | `fun f() = expr` |
| Void | `void` / omit | `Unit` (often omitted) |
| Method in class | class method | `fun` inside class |
| Callback prop | `onPress={() =>}` | `onClick = { }` |

## 6. Code Practice Setup

Workbook Compose project; Section 7 replaces `MainActivity.kt`.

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
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RnComposeWorkbookTheme

fun add(a: Int, b: Int = 1): Int = a + b

fun greet(name: String, excited: Boolean = false): String {
    val base = "Hi $name"
    return if (excited) "$base!" else base
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RnComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    FunctionsScreen(Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
private fun FunctionsScreen(modifier: Modifier = Modifier) {
    var score by remember { mutableIntStateOf(0) }
    Column(
        modifier = modifier.padding(24.dp).fillMaxSize(),
        verticalArrangement = Arrangement.spacedBy(10.dp)
    ) {
        Text("Functions in Kotlin", style = MaterialTheme.typography.headlineMedium)
        Text(greet(name = "RN Dev"))
        Text(greet(name = "RN Dev", excited = true))
        Text("add(5) with default b=1 → ${add(5)}")
        Text("Score: $score")
        Button(onClick = { score = add(score) }) { Text("add(score) +1") }
    }
}
```

## 8. How to Run

Run ▶; tap button to increment score using `add(score)`.

## 9. Expected Output

Greet lines (plain and excited), `add(5) → 6`, score starting at 0 and increasing by 1 per tap.

## 10. Practice Task

1. Add `fun multiply(a: Int, factor: Int = 2): Int`.
2. Add second button **Double** calling `score = multiply(score)`.
3. Extract `ScoreRow(score: Int)` composable function (like a small child component).
4. Screenshot with score > 0; paste in Section 11.

## 11. Practice Area

### My Practiced Code

```kotlin


```

### What I Changed

- 
- 
- 

## 12. Screenshot Proof

**Filename:** `01-kotlin-basics-for-react-native-devs-05-functions-in-kotlin.png`

## 13. Common Mistakes

- **Missing `fun` keyword** — TS habits write bare function names.
- **Using `return` in single-expression `=` function incorrectly** — use block body `{ return x }` if needed.
- **Wrong lambda signature for `onClick`** — expects `() -> Unit`, no params unless you wrap.
- **Overusing class static methods** — top-level `fun` in same file is idiomatic.
- **Semicolons after function blocks** — not needed.

## 14. Summary

`fun`, default/named parameters, and `= expr` bodies are the Kotlin equivalent of TS functions and arrow handlers. Compose buttons and composables are where you will use these most—next topics add data classes and lambdas in depth.
