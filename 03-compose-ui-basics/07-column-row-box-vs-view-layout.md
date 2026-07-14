# Column, Row, Box vs View Layout

## 1. Goal

Map React Native's `<View>` layout containers to Compose's `Column`, `Row`, and `Box`—the three fundamental layout composables that replace most View nesting patterns.

## 2. Why This Matters for React Native Developers

In React Native, a `<View>` with `flexDirection: 'column'` or `'row'` handles most layout. Compose splits this into explicit layout composables with clearer intent. Learning which to use prevents over-nesting.

## 3. React Native Mental Model

```tsx
// Vertical stack
<View style={{ flexDirection: "column", gap: 8 }}>
  <Text>Item 1</Text>
  <Text>Item 2</Text>
</View>

// Horizontal row
<View style={{ flexDirection: "row", justifyContent: "space-between" }}>
  <Text>Left</Text>
  <Text>Right</Text>
</View>

// Overlay / absolute positioning
<View style={{ width: 200, height: 100 }}>
  <Image source={bg} style={{ width: "100%", height: "100%" }} />
  <Text style={{ position: "absolute", bottom: 8, left: 8, color: "white" }}>
    Overlay
  </Text>
</View>
```

One `<View>` component handles all directions via `flexDirection` and `position`.

## 4. Jetpack Compose Mental Model

```kotlin
// Vertical stack
Column(verticalArrangement = Arrangement.spacedBy(8.dp)) {
    Text("Item 1")
    Text("Item 2")
}

// Horizontal row
Row(horizontalArrangement = Arrangement.SpaceBetween) {
    Text("Left")
    Text("Right")
}

// Overlay / stacking
Box(modifier = Modifier.size(200.dp, 100.dp)) {
    Image(...)  // background layer
    Text("Overlay", modifier = Modifier.align(Alignment.BottomStart))  // foreground
}
```

Each layout composable has a specific purpose: `Column` = vertical, `Row` = horizontal, `Box` = stack/overlap.

## 5. React Native vs Jetpack Compose Comparison

| React Native | Jetpack Compose | Purpose |
|---|---|---|
| `<View flexDirection="column">` | `Column { }` | Vertical stacking |
| `<View flexDirection="row">` | `Row { }` | Horizontal arrangement |
| `<View>` with absolute children | `Box { }` | Layering / overlay |
| `gap: 8` | `Arrangement.spacedBy(8.dp)` | Spacing between children |
| `justifyContent` | `verticalArrangement` / `horizontalArrangement` | Main axis distribution |
| `alignItems` | `horizontalAlignment` / `verticalAlignment` | Cross axis alignment |
| `position: "absolute"` | `Modifier.align(Alignment.*)` inside Box | Position within parent |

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
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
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
                    ColumnRowBoxDemo(
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@Composable
fun ColumnRowBoxDemo(modifier: Modifier = Modifier) {
    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(20.dp)
    ) {
        Text(
            text = "Column, Row, Box vs View",
            style = MaterialTheme.typography.headlineSmall
        )

        // Column demo
        Text("Column (vertical stack):", style = MaterialTheme.typography.titleMedium)
        Column(
            modifier = Modifier
                .fillMaxWidth()
                .clip(RoundedCornerShape(8.dp))
                .background(MaterialTheme.colorScheme.primaryContainer)
                .padding(12.dp),
            verticalArrangement = Arrangement.spacedBy(4.dp)
        ) {
            Text("Item 1")
            Text("Item 2")
            Text("Item 3")
        }

        // Row demo
        Text("Row (horizontal):", style = MaterialTheme.typography.titleMedium)
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .clip(RoundedCornerShape(8.dp))
                .background(MaterialTheme.colorScheme.secondaryContainer)
                .padding(12.dp),
            horizontalArrangement = Arrangement.SpaceBetween
        ) {
            Text("Left")
            Text("Center")
            Text("Right")
        }

        // Box demo
        Text("Box (overlay):", style = MaterialTheme.typography.titleMedium)
        Box(
            modifier = Modifier
                .fillMaxWidth()
                .height(80.dp)
                .clip(RoundedCornerShape(8.dp))
                .background(MaterialTheme.colorScheme.tertiaryContainer)
        ) {
            Text(
                text = "Background layer",
                modifier = Modifier.align(Alignment.Center)
            )
            Text(
                text = "Overlay ↘",
                modifier = Modifier
                    .align(Alignment.BottomEnd)
                    .padding(8.dp),
                style = MaterialTheme.typography.labelLarge,
                color = MaterialTheme.colorScheme.primary
            )
        }
    }
}

@Preview(showBackground = true)
@Composable
private fun ColumnRowBoxDemoPreview() {
    RNComposeWorkbookTheme {
        ColumnRowBoxDemo()
    }
}
```

## 8. How to Run

1. Replace `MainActivity.kt` with the code above.
2. Fix package and theme import.
3. Run on emulator or device.

## 9. Expected Output

A scrollable screen showing three labeled sections:
1. **Column** — three items stacked vertically in a colored container.
2. **Row** — Left, Center, Right spaced across a horizontal bar.
3. **Box** — centered background text with an overlay label in the bottom-right corner.

## 10. Practice Task

Add a fourth section using `Box` with two overlapping colored rectangles (use `Modifier.align` to offset one). Label it "Box stacking demo."

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified code here.
```

### What I Changed

- 

## 12. Screenshot Proof

Screenshot showing all three layout sections (Column, Row, Box).

Suggested filename: `03-07-column-row-box.png`

## 13. Common Mistakes

- **Using Box for everything:** Prefer Column/Row when you don't need overlapping.
- **Forgetting alignment parameters:** Column uses `horizontalAlignment`; Row uses `verticalAlignment`.
- **Nesting too deeply:** Compose Column/Row are cheap, but deep nesting hurts readability—same as RN.
- **Confusing arrangement vs alignment:** Arrangement controls spacing along the main axis; alignment controls the cross axis.

## 14. Summary

React Native's flexible `<View>` maps to three explicit Compose layouts: `Column` for vertical, `Row` for horizontal, and `Box` for stacking/overlays. Choosing the right layout composable makes your code clearer and mirrors the flexbox patterns you already know.
