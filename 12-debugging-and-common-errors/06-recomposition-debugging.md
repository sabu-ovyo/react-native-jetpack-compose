# Recomposition Debugging

## 1. Goal

Understand why Compose recomposes and use `Log.d`, Layout Inspector, and recomposition counters to debug unnecessary redraws—parallel to React re-render profiling.

## 2. Why This Matters for React Native Developers

React `console.log` in render shows re-renders; Compose recomposes when state read during composition changes. RN devs may over-use `remember` or put unstable lambdas in child props—same performance smells as inline objects in JSX deps.

## 3. React Native Mental Model

```javascript
function Child({ onPress }) {
  console.log('Child render');
  return <Button onPress={onPress} />;
}
```

## 4. Jetpack Compose Mental Model

```kotlin
@Composable
fun Child(onPress: () -> Unit) {
    Log.d("Recompose", "Child recomposed")
    Button(onClick = onPress) { Text("Tap") }
}
```

Use **Layout Inspector → Show recomposition counts** in Android Studio.

## 5. React Native vs Jetpack Compose Comparison

| RN | Compose |
|----|---------|
| React DevTools highlight updates | Layout Inspector recomposition counts |
| `useMemo` / `useCallback` | `remember`, stable lambdas |
| Context value change | `StateFlow` / `mutableStateOf` read |
| React.memo | `skippable` composables / stability |

## 6. Code Practice Setup

Enable recomposition highlighting in Compose options (Android Studio). Demo logs parent/child recomposition counts.

## 7. Copy-Paste Working Code

**`MainActivity.kt`:**

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import android.util.Log
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Button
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
                RecompositionParent()
            }
        }
    }
}

@Composable
fun RecompositionParent() {
    var parentClicks by remember { mutableStateOf(0) }
    var childClicks by remember { mutableStateOf(0) }

    Log.d("Recompose", "Parent composed — parentClicks=$parentClicks")

    Column(Modifier.padding(24.dp)) {
        Text("Recomposition Debugging")
        Text("Parent clicks: $parentClicks")
        Button(onClick = { parentClicks++ }) { Text("Bump parent state") }

        // Child reads only childClicks — should not recompose when parentClicks changes
        // if stably structured (still in same parent scope — demo shows logging)
        RecompositionChild(
            childClicks = childClicks,
            onChildClick = { childClicks++ }
        )
    }
}

@Composable
fun RecompositionChild(childClicks: Int, onChildClick: () -> Unit) {
    Log.d("Recompose", "Child composed — childClicks=$childClicks")
    Text("Child clicks: $childClicks")
    Button(onClick = onChildClick) { Text("Bump child state") }
}
```

## 8. How to Run

1. Filter Logcat `Recompose`.
2. Tap **Bump parent state** — observe parent + child logs (child may still recompose if parent recomposes entire body—note in practice).
3. Open Layout Inspector during debug session for recomposition counts.

## 9. Expected Output

Log lines on each composition. Parent button increases parent log lines; analyze whether child logs unnecessarily.

## 10. Practice Task

1. Extract child to separate file with stable parameters; reduce child recompositions.
2. Use `remember { { childClicks++ } }` for callback stability experiment.
3. Compare to `React.memo` experiment in RN notes.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot Logcat recompose logs or Layout Inspector recomposition overlay.

Save as: `screenshots/12-debugging/06-recomposition.png`

## 13. Common Mistakes

- **Logging in composable without understanding spam** — use side-effect logging sparingly.
- **Unstable lambda parameters** — new instance each parent recomposition.
- **Putting ever-changing object in remember keys** — beats caching.
- **Optimizing prematurely** — measure with Layout Inspector first.

## 14. Summary

Recomposition is Compose’s re-render. Debug with Logcat tags, Layout Inspector counts, and stable state/callbacks—same instincts as React render debugging, different tooling. Fix structure before micro-optimizing.
