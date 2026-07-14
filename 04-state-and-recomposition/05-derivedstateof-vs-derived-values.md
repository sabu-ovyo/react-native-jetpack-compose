# derivedStateOf vs Derived Values

## 1. Goal

Learn when to use `derivedStateOf` to compute values from other state efficiently—similar to `useMemo` in React—and understand the difference between plain derived calculations and Compose's optimized derived state.

## 2. Why This Matters for React Native Developers

In React, you might use `useMemo` to avoid recalculating expensive values on every render. In Compose, simple calculations can be plain `val` expressions, but `derivedStateOf` adds an optimization: the derived value only triggers recomposition when the *result* changes, not when intermediate inputs change.

## 3. React Native Mental Model

```tsx
function TodoList({ todos }: { todos: Todo[] }) {
  const [filter, setFilter] = useState<"all" | "done">("all");

  const completedCount = todos.filter(t => t.done).length;
  const showBadge = useMemo(
    () => completedCount > 0,
    [completedCount]
  );

  return (
    <View>
      {showBadge && <Badge count={completedCount} />}
    </View>
  );
}
```

Simple derived values are inline. `useMemo` prevents recalculation and can stabilize references.

## 4. Jetpack Compose Mental Model

```kotlin
@Composable
fun TodoList(todos: List<Todo>) {
    var filter by remember { mutableStateOf(Filter.ALL) }

    // Simple derivation — recalculates every recomposition (fine for cheap ops)
    val completedCount = todos.count { it.done }

    // derivedStateOf — only triggers recomposition when result changes
    val showBadge by remember { derivedStateOf { completedCount > 0 } }

    if (showBadge) { Badge(count = completedCount) }
}
```

Use plain `val` for cheap calculations. Use `derivedStateOf` when the computation depends on frequently-changing state but the result changes less often.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Simple derived value | `const x = a + b` in render | `val x = a + b` in composable |
| Memoized derivation | `useMemo(() => ..., [deps])` | `derivedStateOf { ... }` |
| Recompute trigger | When deps change | When read state changes |
| Recomposition trigger | Component re-renders | Only when derived result changes |
| Expensive computation | `useMemo` recommended | `derivedStateOf` or `remember(key) { }` |
| Import | `useMemo` from React | `derivedStateOf` from runtime |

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
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.Button
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Surface
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.derivedStateOf
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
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
                    DerivedStateDemo(
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@Composable
fun DerivedStateDemo(modifier: Modifier = Modifier) {
    var first by remember { mutableIntStateOf(2) }
    var second by remember { mutableIntStateOf(3) }

    // Plain derived value — recalculated every recomposition
    val sum = first + second
    val product = first * second

    // derivedStateOf — only recomposes readers when result changes
    val isLargeSum by remember {
        derivedStateOf { sum > 10 }
    }

    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(
            text = "derivedStateOf vs Derived Values",
            style = MaterialTheme.typography.headlineSmall
        )
        Text(
            text = "Plain val: sum=$sum, product=$product",
            style = MaterialTheme.typography.bodyLarge
        )

        Row(horizontalArrangement = Arrangement.spacedBy(16.dp)) {
            Column(horizontalAlignment = Alignment.CenterHorizontally) {
                Text("First: $first", style = MaterialTheme.typography.titleMedium)
                Row(horizontalArrangement = Arrangement.spacedBy(4.dp)) {
                    Button(onClick = { if (first > 0) first-- }) { Text("-") }
                    Button(onClick = { first++ }) { Text("+") }
                }
            }
            Column(horizontalAlignment = Alignment.CenterHorizontally) {
                Text("Second: $second", style = MaterialTheme.typography.titleMedium)
                Row(horizontalArrangement = Arrangement.spacedBy(4.dp)) {
                    Button(onClick = { if (second > 0) second-- }) { Text("-") }
                    Button(onClick = { second++ }) { Text("+") }
                }
            }
        }

        if (isLargeSum) {
            Surface(
                color = MaterialTheme.colorScheme.errorContainer,
                shape = RoundedCornerShape(8.dp),
                modifier = Modifier.fillMaxWidth()
            ) {
                Text(
                    text = "Sum is greater than 10! (derivedStateOf badge)",
                    modifier = Modifier.padding(12.dp),
                    color = MaterialTheme.colorScheme.onErrorContainer
                )
            }
        } else {
            Text(
                text = "Sum ≤ 10 — badge hidden",
                style = MaterialTheme.typography.bodySmall,
                color = MaterialTheme.colorScheme.onSurfaceVariant
            )
        }
    }
}

@Preview(showBackground = true)
@Composable
private fun DerivedStateDemoPreview() {
    RNComposeWorkbookTheme {
        DerivedStateDemo()
    }
}
```

## 8. How to Run

1. Replace `MainActivity.kt` with the code above.
2. Fix package and theme import.
3. Run on emulator or device.

## 9. Expected Output

Two number steppers (first and second) with +/- buttons. Sum and product display at the top. When sum exceeds 10, a red badge appears saying "Sum is greater than 10!" When sum is 10 or below, a subtle "badge hidden" message shows instead.

## 10. Practice Task

Add a `derivedStateOf` that returns `"Even"` or `"Odd"` based on the product. Display it in a colored chip that only recomposes when even/odd status flips (not on every increment).

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified code here.
```

### What I Changed

- 

## 12. Screenshot Proof

Screenshot showing the badge visible (sum > 10) with specific first/second values.

Suggested filename: `04-05-derivedstateof.png`

## 13. Common Mistakes

- **Using `derivedStateOf` for everything:** Plain `val` is fine for cheap math like `a + b`.
- **Forgetting `remember` wrapper:** `derivedStateOf` should be inside `remember { }`.
- **Reading non-state values inside derivedStateOf:** It tracks state reads during composition, not plain parameters.
- **Confusing with `remember(key) { compute() }`:** `remember` caches a value; `derivedStateOf` tracks state changes and optimizes recomposition.

## 14. Summary

Plain `val` derivations work for simple calculations. Use `derivedStateOf` when a computed value depends on state that changes frequently but the result changes rarely—Compose's optimization similar to React's `useMemo`. Don't overuse it; simple math doesn't need it.
