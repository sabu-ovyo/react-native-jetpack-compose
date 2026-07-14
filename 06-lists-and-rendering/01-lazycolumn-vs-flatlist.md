# LazyColumn vs FlatList

## 1. Goal

Understand how `LazyColumn` maps to React Native's `FlatList`, and build a simple vertical list that only composes visible rows.

## 2. Why This Matters for React Native Developers

Lists are everywhere—feeds, settings, chat threads. In RN you reach for `FlatList` by default; in Compose the equivalent is `LazyColumn`. The API shape is different, but the virtualization idea is the same: only render what is on screen.

## 3. React Native Mental Model

`FlatList` takes a `data` array and a `renderItem` callback. It recycles native views as you scroll.

```tsx
import { FlatList, Text, View } from "react-native";

const fruits = ["Apple", "Banana", "Cherry", "Date", "Elderberry"];

export default function FruitList() {
  return (
    <FlatList
      data={fruits}
      keyExtractor={(item) => item}
      renderItem={({ item }) => (
        <View style={{ padding: 16 }}>
          <Text>{item}</Text>
        </View>
      )}
    />
  );
}
```

Key ideas: `data` drives the list, `renderItem` describes each row, `keyExtractor` helps reconciliation.

## 4. Jetpack Compose Mental Model

`LazyColumn` is a vertically scrolling list that lazily composes items. You declare items inside a lambda scope using `items()` instead of a separate `renderItem` prop.

```kotlin
LazyColumn {
    items(fruits) { fruit ->
        Text(fruit, modifier = Modifier.padding(16.dp))
    }
}
```

Key ideas: DSL-style `items {}` block, composables instead of view recycling, Compose handles recomposition per visible item.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Vertical list | `FlatList` | `LazyColumn` |
| Data source | `data` prop | `items(list)` in scope |
| Row renderer | `renderItem` | Composable lambda in `items {}` |
| Keys | `keyExtractor` | `key = { item -> ... }` in `items()` |
| Horizontal list | `horizontal` prop on FlatList | `LazyRow` |
| Empty component | `ListEmptyComponent` | Conditional UI outside/before list |
| Pull to refresh | `RefreshControl` | `pullToRefresh` modifier (Material 3) |
| Scroll container | FlatList is self-contained | Must give LazyColumn a bounded height |

## 6. Code Practice Setup

- **File:** Replace the entire contents of `MainActivity.kt` in your local Compose project.
- **Package:** Use `com.example.rncomposeworkbook` (replace with your own package name if different).
- **Dependencies:** Material 3 should already be included in a standard Empty Compose Activity template.
- **Action:** Delete everything in `MainActivity.kt`, paste the code from Section 7, fix the package line, then click **Run**.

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
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.HorizontalDivider
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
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
                    LazyColumnVsFlatListDemo(
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

private val demoFruits = listOf(
    "Apple", "Banana", "Cherry", "Date", "Elderberry",
    "Fig", "Grape", "Honeydew", "Kiwi", "Lemon",
    "Mango", "Nectarine", "Orange", "Papaya", "Quince"
)

@Composable
fun LazyColumnVsFlatListDemo(modifier: Modifier = Modifier) {
    LazyColumn(modifier = modifier.fillMaxSize()) {
        item {
            Text(
                text = "LazyColumn ≈ FlatList",
                style = MaterialTheme.typography.headlineSmall,
                modifier = Modifier.padding(16.dp)
            )
            Text(
                text = "Scroll — only visible rows are composed.",
                style = MaterialTheme.typography.bodyMedium,
                modifier = Modifier.padding(horizontal = 16.dp, vertical = 8.dp)
            )
        }
        items(demoFruits, key = { it }) { fruit ->
            Text(
                text = fruit,
                style = MaterialTheme.typography.bodyLarge,
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(horizontal = 16.dp, vertical = 12.dp)
            )
            HorizontalDivider()
        }
    }
}

@Preview(showBackground = true)
@Composable
private fun LazyColumnVsFlatListDemoPreview() {
    RNComposeWorkbookTheme {
        LazyColumnVsFlatListDemo()
    }
}
```

## 8. How to Run

1. Open your Compose project in Android Studio.
2. Replace `MainActivity.kt` with the code above.
3. Update the `package` line and theme import to match your project.
4. Select an emulator or connected device.
5. Click the green **Run** button (or press Ctrl+R / Cmd+R).

## 9. Expected Output

A scrollable vertical list of 15 fruits with a header at the top. Scrolling is smooth; items off-screen are not actively composed until they scroll into view.

## 10. Practice Task

Add a footer `item { }` at the bottom showing `"End of list"`. Change the header to display the total count, e.g. `"15 fruits"`. Add one more fruit to the list and confirm the count updates.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Save a screenshot showing the list header and several fruit rows while scrolled partway down.

Suggested filename: `06-01-lazycolumn-vs-flatlist.png`

## 13. Common Mistakes

- **Using `Column` + `verticalScroll` for long lists:** That composes every row at once—bad for performance. Use `LazyColumn` instead.
- **Forgetting keys:** Without `key`, list updates can cause wrong item animations or state bugs.
- **No height constraint:** `LazyColumn` inside an unbounded parent causes a runtime crash. Use `fillMaxSize()` or a fixed height.
- **Expecting `data` prop:** Compose uses `items(list) { }` inside the LazyColumn scope, not a separate prop.

## 14. Summary

`LazyColumn` is Compose's answer to React Native's `FlatList`. Both virtualize long lists, but Compose uses a DSL (`items {}`) and composable lambdas instead of `data` + `renderItem`. Start every vertical scrollable list with `LazyColumn`, add keys, and give it a bounded height.
