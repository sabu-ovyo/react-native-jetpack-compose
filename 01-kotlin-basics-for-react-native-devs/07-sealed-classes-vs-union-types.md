# Sealed Classes vs Union Types

## 1. Goal

Model finite result states (loading / success / error) with Kotlin `sealed class` hierarchies—the typed alternative to TypeScript union types and discriminated unions common in React Native data fetching.

## 2. Why This Matters for React Native Developers

RN screens often use:

```typescript
type State = { status: 'loading' } | { status: 'error', message: string } | { status: 'success', data: User[] };
```

Compose ViewModels and UI use **sealed classes** with `when` exhaustiveness checking—compiler ensures you handle every case, like a perfect `switch` on `status`.

## 3. React Native Mental Model

```typescript
type UiState =
  | { kind: "loading" }
  | { kind: "error"; message: string }
  | { kind: "success"; items: string[] };

function label(state: UiState): string {
  switch (state.kind) {
    case "loading": return "Loading...";
    case "error": return state.message;
    case "success": return `${state.items.length} items`;
  }
}
```

String literal discriminators (`kind`, `status`) are the tag.

## 4. Jetpack Compose Mental Model

```kotlin
sealed class UiState {
    data object Loading : UiState()
    data class Error(val message: String) : UiState()
    data class Success(val items: List<String>) : UiState()
}

fun label(state: UiState): String = when (state) {
    is UiState.Loading -> "Loading..."
    is UiState.Error -> state.message
    is UiState.Success -> "${state.items.size} items"
}
```

`when` without `else` compiles only if branches are **exhaustive** for sealed types.

## 5. React Native vs Jetpack Compose Comparison

| Idea | TypeScript | Kotlin sealed class |
|------|------------|---------------------|
| Finite states | union of object types | sealed hierarchy |
| Tag field | `kind`, `status` | type itself (`is Success`) |
| Narrowing | `switch` / `if` | `when` + smart cast |
| Exhaustiveness | eslint/manual | compiler enforced |
| Singleton state | `{ kind: 'loading' }` | `data object Loading` |
| Payload state | `{ kind: 'error', message }` | `data class Error(...)` |

## 6. Code Practice Setup

Workbook project; Section 7 code uses Material 3 `when` rendering.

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

sealed class UiState {
    data object Loading : UiState()
    data class Error(val message: String) : UiState()
    data class Success(val items: List<String>) : UiState()
}

fun describe(state: UiState): String = when (state) {
    is UiState.Loading -> "Loading..."
    is UiState.Error -> "Error: ${state.message}"
    is UiState.Success -> "Success: ${state.items.joinToString()}"
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RnComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    SealedClassScreen(Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
private fun SealedClassScreen(modifier: Modifier = Modifier) {
    var state by remember { mutableStateOf<UiState>(UiState.Loading) }
    Column(
        modifier = modifier.padding(24.dp).fillMaxSize(),
        verticalArrangement = Arrangement.spacedBy(10.dp)
    ) {
        Text("Sealed Classes", style = MaterialTheme.typography.headlineMedium)
        Text(describe(state), style = MaterialTheme.typography.titleMedium)
        Button(onClick = { state = UiState.Success(listOf("RN", "Compose")) }) {
            Text("Success")
        }
        Button(onClick = { state = UiState.Error("Network failed") }) {
            Text("Error")
        }
        Button(onClick = { state = UiState.Loading }) { Text("Loading") }
    }
}
```

## 8. How to Run

Run ▶; tap each button; description line updates per state.

## 9. Expected Output

- Loading → "Loading..."
- Success → "Success: RN, Compose"
- Error → "Error: Network failed"
- Buttons switch state without crash

## 10. Practice Task

1. Add `data class Success` field `count: Int` derived from `items.size` in `describe` only—or add explicitly.
2. Add fourth state `Empty` as `data object Empty : UiState()` with message "No items".
3. Update `describe` and add **Empty** button.
4. Confirm Android Studio shows error if you remove a `when` branch—then fix.
5. Screenshot Success state; Section 11.

## 11. Practice Area

### My Practiced Code

```kotlin


```

### What I Changed

- 
- 
- 

## 12. Screenshot Proof

**Filename:** `01-kotlin-basics-for-react-native-devs-07-sealed-classes-vs-union-types.png`

## 13. Common Mistakes

- **Using sealed interface without planning** — `sealed class` is fine for learners.
- **Forgetting `is` in `when` branches** — needed for smart cast to payload fields.
- **Open hierarchy elsewhere** — sealed restricts subclasses to same file/module.
- **Enum for complex payloads** — enums poor for `Error(message)`; sealed class fits.
- **Non-exhaustive `when` with else hiding bugs** — remove `else` to let compiler help.

## 14. Summary

Sealed classes are discriminated unions with compiler-backed exhaustiveness—ideal for Compose UI state machines you already model in TS with union types. Pair with `when` in composables the way you `switch` on `status` in RN render.
