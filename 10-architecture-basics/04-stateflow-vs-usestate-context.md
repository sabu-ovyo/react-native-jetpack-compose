# StateFlow vs useState / Context

## 1. Goal

Use `StateFlow` in ViewModels and collect it in Compose—compared to React `useState` and React Context for sharing state across components.

## 2. Why This Matters for React Native Developers

RN uses `useState` locally and Context/Redux globally. Compose uses `remember { mutableStateOf }` locally and `StateFlow`/`ViewModel` for screen or app state. Picking the right layer avoids prop drilling and unnecessary recompositions.

## 3. React Native Mental Model

```javascript
// Local
const [count, setCount] = useState(0);

// Shared
const ThemeContext = createContext();
// Provider at root, useContext in children
```

## 4. Jetpack Compose Mental Model

```kotlin
// Local in composable
var count by remember { mutableStateOf(0) }

// Screen-level in ViewModel
private val _count = MutableStateFlow(0)
val count: StateFlow<Int> = _count.asStateFlow()

// In UI
val count by viewModel.count.collectAsState()
```

## 5. React Native vs Jetpack Compose Comparison

| Need | React Native | Compose |
|------|--------------|---------|
| Local UI state | `useState` | `remember` + `mutableStateOf` |
| Screen business state | Hook or container | `ViewModel` + `StateFlow` |
| App-wide state | Context / Zustand | Hilt singleton / `CompositionLocal` |
| Subscribe | Re-render on change | `collectAsState()` triggers recomposition |
| Immutable updates | `setState(new)` | `_flow.value = new` |

## 6. Code Practice Setup

1. Create `CounterViewModel` with `StateFlow<Int>`.
2. Create child composable that receives count via parameter vs collecting flow—compare patterns.

## 7. Copy-Paste Working Code

**`app/src/main/java/com/example/rncomposeworkbook/ui/counter/CounterViewModel.kt`**

```kotlin
package com.example.rncomposeworkbook.ui.counter

import androidx.lifecycle.ViewModel
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow

class CounterViewModel : ViewModel() {
    private val _count = MutableStateFlow(0)
    val count: StateFlow<Int> = _count.asStateFlow()

    fun increment() { _count.value += 1 }
    fun decrement() { _count.value -= 1 }
}
```

**`app/src/main/java/com/example/rncomposeworkbook/ui/counter/CounterScreen.kt`**

```kotlin
package com.example.rncomposeworkbook.ui.counter

import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Button
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.collectAsState
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.lifecycle.viewmodel.compose.viewModel

@Composable
fun CounterScreen(viewModel: CounterViewModel = viewModel()) {
    val viewModelCount by viewModel.count.collectAsState()
    var localCount by remember { mutableStateOf(0) }

    Column(Modifier.padding(16.dp)) {
        Text("StateFlow vs useState Demo")
        Text("ViewModel (StateFlow): $viewModelCount")
        Text("Local (mutableStateOf): $localCount")

        Button(onClick = { viewModel.increment() }) { Text("VM +1") }
        Button(onClick = { localCount++ }) { Text("Local +1") }

        CounterChild(label = "Child sees VM", count = viewModelCount)
    }
}

@Composable
fun CounterChild(label: String, count: Int) {
    Text("$label: $count")
}
```

**`MainActivity.kt`:** `setContent { MaterialTheme { CounterScreen() } }`

## 8. How to Run

Tap **VM +1** and **Local +1** independently; rotate device—ViewModel count persists, local count resets if activity recreates (unless saved—ViewModel does not reset).

## 9. Expected Output

Two counters on screen; ViewModel counter survives rotation; local `remember` state may reset on full recreation.

## 10. Practice Task

1. Share theme preference via `CompositionLocal` and compare to React Context.
2. Combine two flows with `combine` operator in ViewModel.
3. Log every emission in Logcat with `.onEach { Log.d(...) }` in ViewModel init.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot counters before/after rotation showing ViewModel persistence.

Save as: `screenshots/10-architecture/04-stateflow-vs-usestate.png`

## 13. Common Mistakes

- **Exposing `MutableStateFlow` publicly** — expose read-only `StateFlow`.
- **Using StateFlow for tiny local animation** — use `mutableStateOf` instead.
- **Collecting flow in ViewModel** — collect in composable with `collectAsState`.
- **Mutating list in place** — assign new list copy to trigger collectors.

## 14. Summary

`mutableStateOf` = local `useState`; `StateFlow` in ViewModel = shared screen state like a hook or lightweight store. Collect flows with `collectAsState()` in Composables. Choose ViewModel flows for data that survives rotation and outlives individual composables.
