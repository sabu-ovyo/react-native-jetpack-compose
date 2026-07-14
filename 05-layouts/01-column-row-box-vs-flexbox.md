# Column, Row, Box vs Flexbox

## 1. Goal

Deeply understand how Compose `Column`, `Row`, and `Box` map to CSS Flexbox concepts—`flexDirection`, `justifyContent`, `alignItems`, and stacking—so you can translate RN layouts directly.

## 2. Why This Matters for React Native Developers

React Native layout is Flexbox-based. Every `<View>` defaults to `flexDirection: 'column'`. Compose splits this into named layout composables with explicit main/cross axis controls. Mastering this mapping eliminates layout guesswork.

## 3. React Native Mental Model

```tsx
// Column (default flexDirection)
<View style={{ flex: 1, justifyContent: "center", alignItems: "center" }}>
  <Text>Centered</Text>
</View>

// Row
<View style={{ flexDirection: "row", justifyContent: "space-between" }}>
  <Text>Left</Text>
  <Text>Right</Text>
</View>

// Absolute positioning inside a container
<View style={{ width: 200, height: 100 }}>
  <Text style={{ position: "absolute", bottom: 0, right: 0 }}>Corner</Text>
</View>
```

## 4. Jetpack Compose Mental Model

```kotlin
// Column
Column(
    modifier = Modifier.fillMaxSize(),
    verticalArrangement = Arrangement.Center,
    horizontalAlignment = Alignment.CenterHorizontally
) { Text("Centered") }

// Row
Row(horizontalArrangement = Arrangement.SpaceBetween) {
    Text("Left"); Text("Right")
}

// Box (stacking)
Box(Modifier.size(200.dp, 100.dp)) {
    Text("Corner", Modifier.align(Alignment.BottomEnd))
}
```

## 5. React Native vs Jetpack Compose Comparison

| Flexbox | React Native | Jetpack Compose |
|---|---|---|
| `flexDirection: 'column'` | Default View | `Column { }` |
| `flexDirection: 'row'` | View + row | `Row { }` |
| `justifyContent` | Main axis | `verticalArrangement` / `horizontalArrangement` |
| `alignItems` | Cross axis | `horizontalAlignment` / `verticalAlignment` |
| `alignSelf` | Per-child | `Modifier.align()` in parent |
| `position: 'absolute'` | Absolute style | `Box` + `Modifier.align()` |
| `flex: 1` | flex: 1 | `Modifier.weight(1f)` in Row/Column |
| Gap | `gap` property | `Arrangement.spacedBy()` |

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
import androidx.compose.foundation.background
import androidx.compose.foundation.border
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.verticalScroll
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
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
                    FlexboxMappingDemo(
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@Composable
fun LayoutSection(title: String, content: @Composable () -> Unit) {
    Column(verticalArrangement = Arrangement.spacedBy(8.dp)) {
        Text(title, style = MaterialTheme.typography.titleMedium)
        Box(
            modifier = Modifier
                .fillMaxWidth()
                .border(1.dp, MaterialTheme.colorScheme.outline)
                .padding(8.dp)
        ) {
            content()
        }
    }
}

@Composable
fun FlexboxMappingDemo(modifier: Modifier = Modifier) {
    Column(
        modifier = modifier
            .fillMaxSize()
            .verticalScroll(rememberScrollState())
            .padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(20.dp)
    ) {
        Text("Column, Row, Box vs Flexbox", style = MaterialTheme.typography.headlineSmall)

        LayoutSection("Column — flexDirection: column, centered") {
            Column(
                modifier = Modifier
                    .fillMaxWidth()
                    .height(100.dp),
                verticalArrangement = Arrangement.Center,
                horizontalAlignment = Alignment.CenterHorizontally
            ) {
                Text("Centered in Column")
            }
        }

        LayoutSection("Row — flexDirection: row, space-between") {
            Row(
                modifier = Modifier.fillMaxWidth(),
                horizontalArrangement = Arrangement.SpaceBetween,
                verticalAlignment = Alignment.CenterVertically
            ) {
                Text("Left")
                Text("Center")
                Text("Right")
            }
        }

        LayoutSection("Row — spacedBy (gap)") {
            Row(horizontalArrangement = Arrangement.spacedBy(12.dp)) {
                listOf("A", "B", "C").forEach { label ->
                    Box(
                        modifier = Modifier
                            .background(MaterialTheme.colorScheme.primaryContainer)
                            .padding(12.dp)
                    ) {
                        Text(label)
                    }
                }
            }
        }

        LayoutSection("Box — absolute positioning") {
            Box(
                modifier = Modifier
                    .fillMaxWidth()
                    .height(80.dp)
                    .background(MaterialTheme.colorScheme.surfaceVariant)
            ) {
                Text("TopStart", Modifier.align(Alignment.TopStart).padding(4.dp))
                Text("Center", Modifier.align(Alignment.Center))
                Text("BottomEnd", Modifier.align(Alignment.BottomEnd).padding(4.dp))
            }
        }
    }
}

@Preview(showBackground = true)
@Composable
private fun FlexboxMappingDemoPreview() {
    RNComposeWorkbookTheme {
        FlexboxMappingDemo()
    }
}
```

## 8. How to Run

1. Replace `MainActivity.kt` with the code above.
2. Fix package and theme import.
3. Run on emulator or device.

## 9. Expected Output

A scrollable screen with four labeled sections demonstrating Column centering, Row space-between, Row with gap spacing, and Box with aligned corner/center text.

## 10. Practice Task

Add a fifth section recreating a RN-style card: `Row` with a colored `Box` (avatar placeholder) and a `Column` (title + subtitle) using `Arrangement.spacedBy(4.dp)`.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified code here.
```

### What I Changed

- 

## 12. Screenshot Proof

Screenshot showing all layout sections including Row and Box demos.

Suggested filename: `05-01-column-row-box-vs-flexbox.png`

## 13. Common Mistakes

- **Using Box when Column/Row suffices:** Explicit layout composables are clearer.
- **Swapping arrangement and alignment:** Arrangement = main axis; alignment = cross axis.
- **Forgetting scroll wrapper:** Multiple sections may need `verticalScroll` on the parent Column.
- **Assuming flex defaults:** Column/Row have no `flex: 1` by default—use `weight` or `fillMaxSize`.

## 14. Summary

Compose `Column`, `Row`, and `Box` directly map to Flexbox patterns you use in React Native. Column = vertical flex, Row = horizontal flex, Box = stacking/absolute positioning. Arrangement and alignment parameters replace `justifyContent` and `alignItems`.
