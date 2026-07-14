# Recomposition vs Re-render

## 1. Goal

Understand that Compose **recomposes** (re-executes affected composable functions) rather than re-rendering a virtual DOM tree—and learn what triggers recomposition and how Compose skips unnecessary work.

## 2. Why This Matters for React Native Developers

React re-renders components when state or props change, then diffs the virtual DOM. Compose skips the virtual DOM entirely: it re-executes composable functions and diffs the UI tree directly. Knowing this explains performance characteristics and debugging behavior.

## 3. React Native Mental Model

```tsx
function App() {
  const [count, setCount] = useState(0);
  console.log("App rendered"); // runs on every state change

  return (
    <View>
      <Header />           {/* re-renders even if props unchanged */}
      <Counter count={count} />
    </View>
  );
}
```

When `count` changes, React re-renders `App` and typically all its children (unless memoized with `React.memo`).

## 4. Jetpack Compose Mental Model

```kotlin
@Composable
fun App() {
    var count by remember { mutableStateOf(0) }
    println("App recomposed") // runs on every recomposition

    Column {
        StaticHeader()     // skipped if inputs unchanged
        CounterDisplay(count = count)
        Button(onClick = { count++ }) { Text("Increment") }
    }
}

@Composable
fun StaticHeader() {
    println("StaticHeader recomposed")
    Text("My App")
}
```

Compose re-executes composables but can **skip** recomposing children whose parameters haven't changed. No virtual DOM—direct UI tree updates.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Update mechanism | Re-render → reconcile VDOM | Recompose → update UI tree |
| Trigger | setState / prop change | State read during composition changes |
| Granularity | Component level | Composable function level |
| Skip unchanged | `React.memo` (manual) | Automatic slot table skipping |
| Side effects in render | Discouraged | Discouraged (use effects) |
| Debug | React DevTools | Layout Inspector / recomposition counts |
| Whole tree update | Possible (context changes) | Scoped to affected composables |

## 6. Code Practice Setup

- **File:** Replace entire `MainActivity.kt`.
- **Package:** `com.example.rncomposeworkbook`.
- **Action:** Paste Section 7, fix package/theme, click **Run**. Watch Logcat for recomposition logs.

## 7. Copy-Paste Working Code

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import android.util.Log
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
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme

private const val TAG = "Recomposition"

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    RecompositionDemo(
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@Composable
fun StaticHeader() {
    Log.d(TAG, "StaticHeader recomposed")
    Text(
        text = "Static Header (no state)",
        style = MaterialTheme.typography.titleMedium
    )
}

@Composable
fun CounterDisplay(count: Int) {
    Log.d(TAG, "CounterDisplay recomposed with count=$count")
    Text(
        text = "Count: $count",
        style = MaterialTheme.typography.displaySmall
    )
}

@Composable
fun RecompositionDemo(modifier: Modifier = Modifier) {
    Log.d(TAG, "RecompositionDemo recomposed")
    var count by remember { mutableIntStateOf(0) }
    var recomposeCounter by remember { mutableIntStateOf(0) }

    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp)
    ) {
        Text(
            text = "Recomposition vs Re-render",
            style = MaterialTheme.typography.headlineSmall
        )
        Text(
            text = "Open Logcat and filter by 'Recomposition'. Tap buttons and watch logs.",
            style = MaterialTheme.typography.bodyMedium
        )

        StaticHeader()
        CounterDisplay(count = count)

        Text(
            text = "Parent recompositions: $recomposeCounter",
            style = MaterialTheme.typography.bodyLarge
        )

        Button(onClick = {
            count++
            recomposeCounter++
        }) {
            Text("Increment Count")
        }

        Button(onClick = { recomposeCounter++ }) {
            Text("Force Parent Recompose (count unchanged)")
        }

        Text(
            text = "StaticHeader may skip recomposition when count changes " +
                "because its parameters don't change.",
            style = MaterialTheme.typography.bodySmall,
            color = MaterialTheme.colorScheme.onSurfaceVariant
        )
    }
}

@Preview(showBackground = true)
@Composable
private fun RecompositionDemoPreview() {
    RNComposeWorkbookTheme {
        RecompositionDemo()
    }
}
```

## 8. How to Run

1. Replace `MainActivity.kt` with the code above.
2. Open **Logcat** in Android Studio and filter by `Recomposition`.
3. Run the app and tap both buttons, observing which composables log on each tap.

## 9. Expected Output

**UI:** A header, counter, recomposition counter, and two buttons.

**Logcat:** Tapping "Increment Count" logs `RecompositionDemo` and `CounterDisplay`. Tapping "Force Parent Recompose" logs `RecompositionDemo` but `StaticHeader` may be skipped since its inputs haven't changed.

## 10. Practice Task

Add a second state variable `label` and a button that changes only `label`. Observe in Logcat whether `CounterDisplay` recomposes when only `label` changes.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified code here.
```

### What I Changed

- 

## 12. Screenshot Proof

Screenshot of the app UI alongside Logcat showing recomposition log entries.

Suggested filename: `04-03-recomposition-vs-rerender.png`

## 13. Common Mistakes

- **Assuming the whole screen recomposes:** Compose is smarter—only affected composables recompose.
- **Creating new object literals as parameters:** `Modifier.padding(16.dp)` is stable, but `{ id: random() }` forces recomposition every time.
- **Reading state in wrong scope:** Reading state in a non-composable lambda won't track it for recomposition.
- **Side effects in composable body:** Use `LaunchedEffect`/`SideEffect` instead of logging or fetching in the composable body for production code.

## 14. Summary

Recomposition is Compose's equivalent of re-rendering: composable functions re-execute when their read state changes. Unlike React's VDOM diff, Compose updates the UI tree directly and can skip unchanged composables automatically. Understanding recomposition scope is key to Compose performance.
