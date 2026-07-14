# items Rendering vs renderItem

## 1. Goal

Learn how Compose's `items()` DSL replaces React Native's `renderItem` callback, including single items, indexed items, and custom item blocks.

## 2. Why This Matters for React Native Developers

In RN, `renderItem={({ item, index }) => ...}` is the core list pattern. Compose splits this into `item { }` for one-off rows and `items(list) { }` for data-driven rows. Knowing both forms prevents awkward loops inside a `Column`.

## 3. React Native Mental Model

`renderItem` receives `{ item, index }` and returns JSX for one row. You can also use `ListHeaderComponent` and `ListFooterComponent` for non-data rows.

```tsx
<FlatList
  data={tasks}
  renderItem={({ item, index }) => (
    <Text>{index + 1}. {item.title}</Text>
  )}
  ListHeaderComponent={() => <Text>My Tasks</Text>}
/>
```

## 4. Jetpack Compose Mental Model

Inside `LazyColumn`, use `item { }` for headers/footers and `items(list) { item -> }` or `itemsIndexed(list) { index, item -> }` for data rows.

```kotlin
LazyColumn {
    item { Text("My Tasks") }
    itemsIndexed(tasks) { index, task ->
        Text("${index + 1}. ${task.title}")
    }
    item { Text("End") }
}
```

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Data row renderer | `renderItem` | `items(list) { item -> }` |
| Index access | `index` in renderItem | `itemsIndexed(list) { i, item -> }` |
| Header row | `ListHeaderComponent` | `item { }` at top of scope |
| Footer row | `ListFooterComponent` | `item { }` at bottom of scope |
| Separator | `ItemSeparatorComponent` | `HorizontalDivider()` inside item or between items |
| Static rows mixed with data | Header/Footer components | Multiple `item { }` + `items()` blocks |
| Count-based loop | `data={[...Array(n)]}` hack | `items(count) { index -> }` |

## 6. Code Practice Setup

- **File:** Replace the entire contents of `MainActivity.kt` in your local Compose project.
- **Package:** Use `com.example.rncomposeworkbook`.
- **Dependencies:** Standard Material 3 Compose template.
- **Action:** Paste Section 7 code into `MainActivity.kt`, fix package/theme imports, then **Run**.

## 7. Copy-Paste Working Code

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.itemsIndexed
import androidx.compose.material3.HorizontalDivider
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme

data class Task(val id: Int, val title: String, val done: Boolean)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    ItemsRenderingDemo(modifier = Modifier.padding(innerPadding))
                }
            }
        }
    }
}

private val demoTasks = listOf(
    Task(1, "Learn LazyColumn", true),
    Task(2, "Compare renderItem", false),
    Task(3, "Practice items()", false),
    Task(4, "Add header and footer", false),
    Task(5, "Take screenshot", false)
)

@Composable
fun ItemsRenderingDemo(modifier: Modifier = Modifier) {
    LazyColumn(modifier = modifier.fillMaxSize()) {
        item {
            Text(
                text = "items() vs renderItem",
                style = MaterialTheme.typography.headlineSmall,
                modifier = Modifier.padding(16.dp)
            )
            Text(
                text = "Header — like ListHeaderComponent",
                style = MaterialTheme.typography.labelLarge,
                modifier = Modifier.padding(horizontal = 16.dp, vertical = 8.dp)
            )
            HorizontalDivider()
        }

        itemsIndexed(demoTasks, key = { _, task -> task.id }) { index, task ->
            Text(
                text = "${index + 1}. ${task.title}${if (task.done) " ✓" else ""}",
                style = MaterialTheme.typography.bodyLarge,
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(horizontal = 16.dp, vertical = 12.dp)
            )
            HorizontalDivider()
        }

        item {
            Text(
                text = "Footer — like ListFooterComponent (${demoTasks.size} tasks)",
                style = MaterialTheme.typography.labelLarge,
                modifier = Modifier.padding(16.dp)
            )
        }
    }
}

@Preview(showBackground = true)
@Composable
private fun ItemsRenderingDemoPreview() {
    RNComposeWorkbookTheme {
        ItemsRenderingDemo()
    }
}
```

## 8. How to Run

1. Open your Compose project in Android Studio.
2. Replace `MainActivity.kt` with the code above.
3. Fix the `package` and theme import.
4. Run on an emulator or device.

## 9. Expected Output

A list with a header label, five numbered tasks (first marked with ✓), dividers between rows, and a footer showing the task count.

## 10. Practice Task

Add a second `items()` block that renders three static "Quick tips" strings using `item { }` calls before the task list. Use `itemsIndexed` to alternate row background by checking `index % 2`.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Capture the screen showing the header, at least three indexed tasks, and the footer.

Suggested filename: `06-02-items-rendering-vs-renderitem.png`

## 13. Common Mistakes

- **Looping with `forEach` inside LazyColumn:** Use `items()` instead—`forEach` does not register lazy items correctly.
- **Using `items()` for a single row:** Use `item { }` for one-off content; `items(listOf(x))` works but is less clear.
- **Ignoring `itemsIndexed`:** When you need the index, don't manually call `indexOf`—use the built-in overload.
- **Mixing Column scroll with items:** Keep all list content inside one `LazyColumn` scope.

## 14. Summary

Compose replaces `renderItem` with `items()` and `itemsIndexed()` inside a `LazyColumn` scope. Headers and footers become `item { }` blocks. The DSL reads top-to-bottom like your list structure, which maps cleanly once you stop looking for a `renderItem` prop.
