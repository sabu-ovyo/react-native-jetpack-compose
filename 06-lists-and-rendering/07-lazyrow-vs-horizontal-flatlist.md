# LazyRow vs Horizontal FlatList

## 1. Goal

Build a horizontally scrolling list with `LazyRow`, the Compose equivalent of a horizontal `FlatList`.

## 2. Why This Matters for React Native Developers

Carousels, category chips, and story rails all use horizontal lists. In RN you set `horizontal` on `FlatList`; in Compose you swap `LazyColumn` for `LazyRow` and adjust modifiers.

## 3. React Native Mental Model

```tsx
<FlatList
  horizontal
  data={categories}
  keyExtractor={(item) => item.id}
  renderItem={({ item }) => (
    <View style={{ padding: 12, marginRight: 8, backgroundColor: "#eee" }}>
      <Text>{item.label}</Text>
    </View>
  )}
  showsHorizontalScrollIndicator={false}
/>
```

## 4. Jetpack Compose Mental Model

```kotlin
LazyRow(
    horizontalArrangement = Arrangement.spacedBy(8.dp),
    contentPadding = PaddingValues(horizontal = 16.dp)
) {
    items(categories, key = { it.id }) { category ->
        CategoryChip(category)
    }
}
```

Use `Modifier.width()` or fixed-size chips—rows do not stretch vertically by default.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Horizontal list | `FlatList horizontal` | `LazyRow` |
| Vertical list | Default FlatList | `LazyColumn` |
| Item spacing | `marginRight` / `gap` in style | `Arrangement.spacedBy` |
| Content inset | `contentContainerStyle` | `contentPadding` parameter |
| Scroll indicator | `showsHorizontalScrollIndicator` | `Modifier.horizontalScroll` flag on scroll containers |
| Snap / paging | `snapToInterval` / libraries | `Pager` / custom snap modifiers |
| Item width | Fixed width in style | `Modifier.width()` or intrinsic size |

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
import androidx.compose.foundation.layout.PaddingValues
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.width
import androidx.compose.foundation.lazy.LazyRow
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Surface
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme

data class Category(val id: Int, val label: String, val emoji: String)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    LazyRowDemo(modifier = Modifier.padding(innerPadding))
                }
            }
        }
    }
}

private val demoCategories = listOf(
    Category(1, "All", "📋"),
    Category(2, "Work", "💼"),
    Category(3, "Personal", "🏠"),
    Category(4, "Health", "❤️"),
    Category(5, "Travel", "✈️"),
    Category(6, "Food", "🍕"),
    Category(7, "Music", "🎵"),
    Category(8, "Books", "📚")
)

@Composable
fun LazyRowDemo(modifier: Modifier = Modifier) {
    var selectedId by remember { mutableStateOf(1) }

    Column(
        modifier = modifier.fillMaxSize().padding(vertical = 16.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp)
    ) {
        Text(
            text = "LazyRow ≈ horizontal FlatList",
            style = MaterialTheme.typography.headlineSmall,
            modifier = Modifier.padding(horizontal = 16.dp)
        )
        Text(
            text = "Selected: ${demoCategories.first { it.id == selectedId }.label}",
            style = MaterialTheme.typography.titleMedium,
            modifier = Modifier.padding(horizontal = 16.dp)
        )
        LazyRow(
            horizontalArrangement = Arrangement.spacedBy(8.dp),
            contentPadding = PaddingValues(horizontal = 16.dp)
        ) {
            items(demoCategories, key = { it.id }) { category ->
                CategoryChip(
                    category = category,
                    selected = category.id == selectedId,
                    onClick = { selectedId = category.id }
                )
            }
        }
        Text(
            text = "Scroll sideways →",
            style = MaterialTheme.typography.bodySmall,
            modifier = Modifier.padding(horizontal = 16.dp)
        )
    }
}

@Composable
fun CategoryChip(
    category: Category,
    selected: Boolean,
    onClick: () -> Unit
) {
    Surface(
        onClick = onClick,
        shape = MaterialTheme.shapes.medium,
        color = if (selected) MaterialTheme.colorScheme.primary
        else MaterialTheme.colorScheme.surfaceVariant,
        modifier = Modifier.width(100.dp)
    ) {
        Column(
            modifier = Modifier.padding(12.dp),
            horizontalAlignment = androidx.compose.ui.Alignment.CenterHorizontally
        ) {
            Text(category.emoji, style = MaterialTheme.typography.headlineSmall)
            Text(
                category.label,
                style = MaterialTheme.typography.labelLarge,
                color = if (selected) MaterialTheme.colorScheme.onPrimary
                else MaterialTheme.colorScheme.onSurfaceVariant
            )
        }
    }
}

@Preview(showBackground = true)
@Composable
private fun LazyRowDemoPreview() {
    RNComposeWorkbookTheme {
        LazyRowDemo()
    }
}
```

## 8. How to Run

1. Paste into `MainActivity.kt`, fix package/theme.
2. Run and swipe horizontally through category chips.
3. Tap chips to change selection.

## 9. Expected Output

A headline, selected category label, and a horizontal row of emoji category chips. Scrolling reveals off-screen chips; tapping updates selection styling.

## 10. Practice Task

Add a second `LazyRow` below showing "Recent items" as simple text pills. Make selected chip use `border` or elevated `shadow`. Hide horizontal scroll indicator is default—no action needed.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Capture the horizontal chip row scrolled partway with one chip highlighted.

Suggested filename: `06-07-lazyrow-vs-horizontal-flatlist.png`

## 13. Common Mistakes

- **Using LazyColumn with horizontal scroll modifier:** Use `LazyRow` for lazy horizontal lists.
- **Missing fixed width on chips:** Items may collapse or measure oddly—give explicit width or padding.
- **Forgetting contentPadding:** First/last items stick to screen edge without horizontal padding.
- **Nested vertical + horizontal lazy lists:** Requires fixed height on inner LazyRow—plan layout carefully.

## 14. Summary

`LazyRow` is the horizontal counterpart to `LazyColumn`, just as `horizontal FlatList` is to vertical. Same `items()` DSL, same keys, different scroll axis. Use it for chips, carousels, and any sideways virtualized content.
