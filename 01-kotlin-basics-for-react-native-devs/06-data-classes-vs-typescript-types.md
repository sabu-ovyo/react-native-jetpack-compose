# Data Classes vs TypeScript Types

## 1. Goal

Model immutable data with Kotlin `data class`—including `copy()` and destructuring—and relate it to TypeScript `type`/`interface` objects used for props and API JSON in React Native.

## 2. Why This Matters for React Native Developers

Compose UI state is often a `data class` (`UiState`, `User`, `Post`). TS spreads `{ ...user, name }` for updates; Kotlin uses **`copy()`**. Auto-generated `equals`/`hashCode`/`toString` help debugging in Logcat like `console.log(user)` in RN.

## 3. React Native Mental Model

```typescript
type Todo = { id: string; title: string; done: boolean };

const todo: Todo = { id: "1", title: "Learn RN", done: false };
const updated = { ...todo, done: true };

const { title } = todo;
```

Interfaces describe shape; runtime is plain objects.

## 4. Jetpack Compose Mental Model

```kotlin
data class Todo(val id: String, val title: String, val done: Boolean)

val todo = Todo("1", "Learn Compose", false)
val updated = todo.copy(done = true)

val (id, title, done) = todo  // destructuring
```

- `val` properties → immutable fields (preferred for state models)
- `data class` gives `copy`, `componentN`, `equals`, `toString`
- Use in `@Composable` when passing structured props

## 5. React Native vs Jetpack Compose Comparison

| Task | TypeScript | Kotlin data class |
|------|------------|-------------------|
| Define shape | `type` / `interface` | `data class` |
| Immutable update | spread `{...x, field}` | `x.copy(field = v)` |
| Destructure | `const { a } = obj` | `val (a, b) = obj` |
| Equality | referential unless deep | structural `equals` |
| Optional fields | `field?: string` | `String?` or default |
| JSON parsing | manual / Zod | Moshi/serialization later |
| UI props object | single props type | data class param |

## 6. Code Practice Setup

Workbook project; paste Section 7.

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

data class Todo(val id: String, val title: String, val done: Boolean)

@Composable
fun TodoRow(todo: Todo, onToggle: () -> Unit) {
    Column(verticalArrangement = Arrangement.spacedBy(4.dp)) {
        Text("${if (todo.done) "✓" else "○"} ${todo.title}")
        Button(onClick = onToggle) { Text("Toggle") }
    }
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RnComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    DataClassScreen(Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
private fun DataClassScreen(modifier: Modifier = Modifier) {
    var todo by remember {
        mutableStateOf(Todo("1", "Learn data class", false))
    }
    Column(
        modifier = modifier.padding(24.dp).fillMaxSize(),
        verticalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        Text("Data Classes", style = MaterialTheme.typography.headlineMedium)
        Text(todo.toString())
        TodoRow(
            todo = todo,
            onToggle = { todo = todo.copy(done = !todo.done) }
        )
    }
}
```

## 8. How to Run

Run ▶; toggle changes circle and `toString()` output (`done=true/false`).

## 9. Expected Output

Headline, `Todo(...)` debug string, todo row with ○/✓, toggle updates UI via `copy()`.

## 10. Practice Task

1. Add `priority: Int = 0` to `Todo`.
2. Show priority in `TodoRow`.
3. Add button **Mark urgent** setting `copy(priority = 1)` without toggling `done`.
4. Screenshot urgent state; Section 11 paste.

## 11. Practice Area

### My Practiced Code

```kotlin


```

### What I Changed

- 
- 
- 

## 12. Screenshot Proof

**Filename:** `01-kotlin-basics-for-react-native-devs-06-data-classes-vs-typescript-types.png`

## 13. Common Mistakes

- **Mutating `val` fields** — impossible; use `copy`.
- **Using `class` without `data`** — loses `copy`/`equals` for DTOs.
- **Expecting spread syntax** — no `{...todo}`; always `copy`.
- **Huge data classes in one file** — split later by feature; fine for learning.
- **Mixing UI logic inside data class** — keep models dumb like TS types.

## 14. Summary

`data class` is your TS object type plus built-in immutable updates via `copy()`. Compose state pairs `remember { mutableStateOf(Todo(...)) }` with `copy` the way RN uses spread on state objects.
