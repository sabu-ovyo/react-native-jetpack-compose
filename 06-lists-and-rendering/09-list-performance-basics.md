# List Performance Basics

## 1. Goal

Learn practical Compose list performance habits that map to FlatList optimization patterns: keys, stable items, avoiding heavy work in items, and knowing what gets recomposed.

## 2. Why This Matters for React Native Developers

You already know `keyExtractor`, `getItemLayout`, `windowSize`, and `memo` on row components. Compose has different knobs—`key`, immutable models, avoiding nested scroll, and not doing expensive work inside item composables—but the mindset is identical: keep rows cheap and identities stable.

## 3. React Native Mental Model

```tsx
const UserRow = React.memo(({ user }: { user: User }) => (
  <Text>{user.name}</Text>
));

<FlatList
  data={users}
  keyExtractor={(item) => item.id}
  renderItem={({ item }) => <UserRow user={item} />}
  windowSize={5}
  maxToRenderPerBatch={10}
  removeClippedSubviews
/>
```

## 4. Jetpack Compose Mental Model

```kotlin
items(users, key = { it.id }) { user ->
    UserRow(user = user)  // keep this composable light
}

@Composable
fun UserRow(user: User) {
    Text(user.name)  // no heavy computation here
}
```

Compose lazy lists compose only visible items. Heavy filtering/sorting belongs outside the list, in remember or ViewModel.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Row memoization | `React.memo` | Stable params + `@Stable` / `@Immutable` models |
| Keys | `keyExtractor` | `key = { }` on `items()` |
| Prefetch / window | `windowSize`, batch props | Built-in lazy prefetch ( less manual tuning ) |
| Expensive derive | `useMemo` before render | `remember(list) { list.filter {...} }` |
| Item layout size | `getItemLayout` | Usually automatic; fixed height helps |
| Nested lists | Discouraged | Discouraged—same performance pitfall |
| Debug | Flipper, why-did-you-render | Layout Inspector, recomposition counts |

## 6. Code Practice Setup

- **File:** Replace `MainActivity.kt` in your local Compose project.
- **Package:** `com.example.rncomposeworkbook`.
- **Dependencies:** Material 3 Compose template.
- **Action:** Paste Section 7 code, fix package/theme, then **Run**.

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
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.material3.TextField
import androidx.compose.runtime.Composable
import androidx.compose.runtime.derivedStateOf
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme

data class PerfItem(val id: Int, val title: String, val category: String)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    ListPerformanceDemo(modifier = Modifier.padding(innerPadding))
                }
            }
        }
    }
}

private val allItems = List(100) { index ->
    PerfItem(
        id = index,
        title = "Item $index",
        category = if (index % 3 == 0) "Work" else "Personal"
    )
}

@Composable
fun ListPerformanceDemo(modifier: Modifier = Modifier) {
    var query by remember { mutableStateOf("") }

    val filteredItems by remember {
        derivedStateOf {
            if (query.isBlank()) allItems
            else allItems.filter {
                it.title.contains(query, ignoreCase = true) ||
                    it.category.contains(query, ignoreCase = true)
            }
        }
    }

    Column(
        modifier = modifier.fillMaxSize().padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        Text("List Performance Basics", style = MaterialTheme.typography.headlineSmall)
        Text(
            "Filter runs via derivedStateOf — not inside each row.",
            style = MaterialTheme.typography.bodySmall
        )
        TextField(
            value = query,
            onValueChange = { query = it },
            modifier = Modifier.fillMaxWidth(),
            placeholder = { Text("Filter 100 items...") },
            singleLine = true
        )
        Text("Showing ${filteredItems.size} items", style = MaterialTheme.typography.labelLarge)
        LazyColumn(
            modifier = Modifier.fillMaxSize(),
            verticalArrangement = Arrangement.spacedBy(4.dp)
        ) {
            items(filteredItems, key = { it.id }) { item ->
                PerfListRow(item = item)
            }
        }
    }
}

@Composable
fun PerfListRow(item: PerfItem, modifier: Modifier = Modifier) {
    Text(
        text = "${item.title} · ${item.category}",
        style = MaterialTheme.typography.bodyLarge,
        modifier = modifier
            .fillMaxWidth()
            .padding(vertical = 8.dp)
    )
}

@Preview(showBackground = true)
@Composable
private fun ListPerformanceDemoPreview() {
    RNComposeWorkbookTheme {
        ListPerformanceDemo()
    }
}
```

## 8. How to Run

1. Paste into `MainActivity.kt`, fix package/theme.
2. Run and scroll through 100 items smoothly.
3. Type in the filter field—list shrinks without jank because filtering uses `derivedStateOf`.

## 9. Expected Output

A search field, count label, and scrollable list of 100 lightweight rows. Filtering updates the visible count and list contents instantly.

## 10. Practice Task

Add an anti-pattern toggle that filters inside `items {}` (comment why it is bad). Mark `PerfItem` with `@Immutable` and read about `@Stable`. Enable "Show recomposition counts" in Compose Layout Inspector while scrolling.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Show the list with filter text entered and a reduced item count visible.

Suggested filename: `06-09-list-performance-basics.png`

## 13. Common Mistakes

- **Filtering/sorting inside item lambda:** Runs per visible row instead of once per query change.
- **Unstable keys or missing keys:** Causes extra recomposition and lost state.
- **Heavy images without sizing:** Always set explicit size for async images in lists.
- **Nested LazyColumn inside LazyColumn:** Causes measurement errors and terrible performance.
- **Creating new list instances every recomposition:** Use `remember` or hoist state up.

## 14. Summary

Compose lazy lists are fast by default, but you still optimize like RN: stable keys, cheap row composables, hoist filtering/sorting with `remember`/`derivedStateOf`, and avoid nested lazy layouts. No exact `windowSize` prop—trust virtualization and profile with Layout Inspector.
