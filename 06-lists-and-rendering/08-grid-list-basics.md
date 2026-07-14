# Grid List Basics

## 1. Goal

Build a two-column grid with `LazyVerticalGrid`, mapping React Native grid patterns (e.g. `numColumns` on FlatList) to Compose.

## 2. Why This Matters for React Native Developers

Product grids, photo galleries, and dashboard tiles often need multiple columns. RN's `FlatList` with `numColumns={2}` is the common approach; Compose uses `LazyVerticalGrid` with `GridCells`.

## 3. React Native Mental Model

```tsx
<FlatList
  data={products}
  numColumns={2}
  keyExtractor={(item) => item.id}
  columnWrapperStyle={{ gap: 8 }}
  renderItem={({ item }) => (
    <View style={{ flex: 1, margin: 4 }}>
      <Text>{item.name}</Text>
    </View>
  )}
/>
```

Note: with `numColumns > 1`, RN requires special handling for headers and spacing.

## 4. Jetpack Compose Mental Model

```kotlin
LazyVerticalGrid(
    columns = GridCells.Fixed(2),
    horizontalArrangement = Arrangement.spacedBy(8.dp),
    verticalArrangement = Arrangement.spacedBy(8.dp)
) {
    items(products, key = { it.id }) { product ->
        ProductCard(product)
    }
}
```

`GridCells.Adaptive(minSize)` auto-fits columns by minimum cell width—great for tablets.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Multi-column list | `FlatList numColumns` | `LazyVerticalGrid` |
| Column count | Integer prop | `GridCells.Fixed(n)` |
| Responsive columns | Manual dimension math | `GridCells.Adaptive(minSize)` |
| Horizontal grid | Transpose hack / libraries | `LazyHorizontalGrid` |
| Item spacing | `columnWrapperStyle` / margins | `horizontalArrangement` / `verticalArrangement` |
| Full-width header | Separate View above list | `item(span = { GridItemSpan(maxLineSpan) })` |
| Keys | `keyExtractor` | `key = { }` on `items()` |

## 6. Code Practice Setup

- **File:** Replace `MainActivity.kt` in your local Compose project.
- **Package:** `com.example.rncomposeworkbook`.
- **Dependencies:** Add foundation lazy grid (included in standard Compose BOM):
  ```kotlin
  // Usually already available via compose BOM — no extra line needed.
  // Import: androidx.compose.foundation.lazy.grid.*
  ```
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
import androidx.compose.foundation.lazy.grid.GridCells
import androidx.compose.foundation.lazy.grid.LazyVerticalGrid
import androidx.compose.foundation.lazy.grid.items
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Surface
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme

data class Product(val id: Int, val name: String, val price: String)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    GridListDemo(modifier = Modifier.padding(innerPadding))
                }
            }
        }
    }
}

private val demoProducts = List(12) { index ->
    Product(
        id = index + 1,
        name = "Product ${index + 1}",
        price = "$${(index + 1) * 5}.99"
    )
}

@Composable
fun GridListDemo(modifier: Modifier = Modifier) {
    Column(modifier = modifier.fillMaxSize()) {
        Text(
            text = "Grid List Basics",
            style = MaterialTheme.typography.headlineSmall,
            modifier = Modifier.padding(16.dp)
        )
        Text(
            text = "LazyVerticalGrid — like FlatList numColumns={2}",
            style = MaterialTheme.typography.bodyMedium,
            modifier = Modifier.padding(horizontal = 16.dp, vertical = 4.dp)
        )
        LazyVerticalGrid(
            columns = GridCells.Fixed(2),
            modifier = Modifier.fillMaxSize(),
            contentPadding = PaddingValues(16.dp),
            horizontalArrangement = Arrangement.spacedBy(8.dp),
            verticalArrangement = Arrangement.spacedBy(8.dp)
        ) {
            items(demoProducts, key = { it.id }) { product ->
                ProductGridCard(product = product)
            }
        }
    }
}

@Composable
fun ProductGridCard(product: Product, modifier: Modifier = Modifier) {
    Surface(
        modifier = modifier.fillMaxWidth(),
        shape = MaterialTheme.shapes.medium,
        tonalElevation = 2.dp
    ) {
        Column(modifier = Modifier.padding(12.dp)) {
            Surface(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(bottom = 8.dp),
                color = MaterialTheme.colorScheme.primaryContainer,
                shape = MaterialTheme.shapes.small
            ) {
                Text(
                    text = "🛍️",
                    modifier = Modifier.padding(24.dp),
                    style = MaterialTheme.typography.headlineMedium
                )
            }
            Text(product.name, style = MaterialTheme.typography.titleSmall)
            Text(product.price, style = MaterialTheme.typography.bodyMedium)
        }
    }
}

@Preview(showBackground = true)
@Composable
private fun GridListDemoPreview() {
    RNComposeWorkbookTheme {
        GridListDemo()
    }
}
```

## 8. How to Run

1. Paste into `MainActivity.kt`, fix package/theme.
2. Run and scroll the two-column product grid.

## 9. Expected Output

A header plus a scrollable 2-column grid of 12 product cards with emoji placeholder, name, and price.

## 10. Practice Task

Switch to `GridCells.Adaptive(minSize = 160.dp)` and test on a tablet emulator. Add a full-width grid header item using `item { }` above the product items. Try three columns with `GridCells.Fixed(3)`.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Capture the grid showing at least two full rows (four cards) with visible spacing.

Suggested filename: `06-08-grid-list-basics.png`

## 13. Common Mistakes

- **Using LazyColumn with Row chunks:** Works for small lists but loses grid virtualization benefits.
- **Missing `fillMaxWidth()` on cards:** Cells may not share width evenly.
- **Forgetting keys in grid:** Same key rules as LazyColumn apply.
- **Nested scroll conflicts:** Grid inside Column needs `Modifier.weight(1f)` or `fillMaxSize()`.

## 14. Summary

`LazyVerticalGrid` with `GridCells.Fixed` or `Adaptive` replaces RN's `numColumns` FlatList. Spacing is declarative via `Arrangement`, keys work the same, and adaptive cells handle responsive layouts without manual math.
