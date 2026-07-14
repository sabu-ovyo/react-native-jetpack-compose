# val / var vs const / let

## 1. Goal

Use `val` and `var` correctly in Kotlin—matching your mental model of `const` and `let` in TypeScript—and see how immutability interacts with Compose state (where `val` bindings still “change” via delegation).

## 2. Why This Matters for React Native Developers

Misusing `var` everywhere makes Compose state harder to reason about. RN devs rely on `const` for components and `let` for counters; Kotlin’s `val` is **default** and encouraged. Understanding when `var` is required (e.g. `mutableStateOf`) prevents compile errors and bad habits.

## 3. React Native Mental Model

```typescript
const APP_NAME = "MyApp";        // never reassigned
const Header = () => <Text />;   // component reference fixed

let taps = 0;                    // reassigned
taps = taps + 1;

// const object: fields can still mutate
const user = { name: "Sam" };
user.name = "Alex";
```

`const` ≠ deep freeze. `let` = reassignable binding.

## 4. Jetpack Compose Mental Model

```kotlin
val appName = "MyApp"            // read-only binding
// val header: @Composable () -> Unit = { Text("Hi") }  // rare pattern

var taps = 0
taps += 1

val user = mutableMapOf("name" to "Sam")
user["name"] = "Alex"

// Compose state: val + delegate
var count by remember { mutableStateOf(0) }  // `var` required for `by`
count++
```

`val` means **no reassignment** of that binding—not necessarily immutable object contents. Compose uses `var` with `by remember { mutableStateOf() }` to trigger recomposition.

## 5. React Native vs Jetpack Compose Comparison

| Idea | TypeScript | Kotlin |
|------|------------|--------|
| Prefer for defaults | `const` | `val` |
| Reassign counter | `let x = 0; x++` | `var x = 0; x++` |
| True constant | `const X = 1` (primitive) | `const val X = 1` (top-level/primitive) |
| Component definition | `const MyComp = () => ...` | `fun MyComp()` or `@Composable fun` |
| UI state hook | `useState` returns `[val, set]` | `var state by remember { mutableStateOf() }` |
| Immutability style | `const` + new objects | `val` + `copy()` on data classes |

## 6. Code Practice Setup

Workbook Compose project; replace `MainActivity.kt` with Section 7.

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

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RnComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    ValVarScreen(Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
private fun ValVarScreen(modifier: Modifier = Modifier) {
    val title = "val / var demo"           // like const message string
    var localTaps by remember { mutableIntStateOf(0) }  // like let + useState

    Column(
        modifier = modifier.padding(24.dp).fillMaxSize(),
        verticalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        Text(title, style = MaterialTheme.typography.headlineMedium)
        Text("title uses val (fixed binding)")
        Text("localTaps uses var + remember (like let counter)")
        Text("Taps: $localTaps", style = MaterialTheme.typography.headlineSmall)
        Button(onClick = { localTaps++ }) { Text("Tap (+1)") }
    }
}
```

## 8. How to Run

Gradle sync → Run ▶ on emulator/device.

## 9. Expected Output

- Static title and explanation lines.
- **Taps: 0** initially; increments on each button press.
- UI recomposes without full activity restart.

## 10. Practice Task

1. Add `const val MAX_TAPS = 5` at file level (below imports).
2. Disable the button when `localTaps >= MAX_TAPS` (hint: `enabled = localTaps < MAX_TAPS`).
3. Show `Text("Max: $MAX_TAPS")` using the constant.
4. Screenshot at taps = 3.
5. Paste code in Section 11.

## 11. Practice Area

### My Practiced Code

```kotlin


```

### What I Changed

- 
- 
- 

## 12. Screenshot Proof

**Filename:** `01-kotlin-basics-for-react-native-devs-02-val-var-vs-const-let.png`

## 13. Common Mistakes

- **Using `var` for strings that never change** — use `val` for `title`-style values.
- **Trying `val` with `by mutableStateOf`** — delegate setter needs `var`.
- **Confusing `val` list with immutable list** — `val list = mutableListOf()` can still `.add()`.
- **Expecting `const` inside functions** — `const val` only at top level or in `object`.
- **Mutating state without `remember`** — counter resets every recomposition; always `remember` UI state.

## 14. Summary

Default to `val`; use `var` when reassignment is the point—especially Compose state. Map `const`→`val`/`const val` and `let`→`var` for counters, with `remember { mutableStateOf }` as the Compose counterpart to `useState`.
