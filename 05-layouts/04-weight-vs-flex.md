# weight vs flex

## 1. Goal

Learn how Compose's `Modifier.weight()` distributes remaining space among siblings—equivalent to React Native's `flex: 1`—and understand when to use weight vs fillMaxSize.

## 2. Why This Matters for React Native Developers

`flex: 1` is one of the most used RN layout properties. In Compose, `weight` only works inside `Row` or `Column` scope and distributes **remaining** space after fixed-size siblings are measured. This subtle difference trips up many RN developers.

## 3. React Native Mental Model

```tsx
<View style={{ flexDirection: "row", height: 60 }}>
  <View style={{ width: 60, backgroundColor: "red" }} />
  <View style={{ flex: 1, backgroundColor: "green" }} />
  <View style={{ flex: 2, backgroundColor: "blue" }} />
</View>
```

Fixed-width sidebar + two flex siblings sharing remaining space 1:2.

## 4. Jetpack Compose Mental Model

```kotlin
Row(modifier = Modifier.height(60.dp)) {
    Box(Modifier.size(60.dp).background(Color.Red))
    Box(Modifier.weight(1f).fillMaxHeight().background(Color.Green))
    Box(Modifier.weight(2f).fillMaxHeight().background(Color.Blue))
}
```

`weight(1f)` and `weight(2f)` split remaining space in a 1:2 ratio. Must be direct child of Row/Column.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Share remaining space | `flex: 1` | `Modifier.weight(1f)` |
| Proportional sharing | `flex: 2` vs `flex: 1` | `weight(2f)` vs `weight(1f)` |
| Fixed size sibling | `width: 60` | `Modifier.width(60.dp)` |
| Scope required | Any flex container | Must be inside Row/Column scope |
| Fill cross axis | `alignSelf: 'stretch'` | `fillMaxHeight()` / `fillMaxWidth()` |
| No flex | Omit flex property | Don't add weight modifier |
| Nested flex | Supported | Nested Row/Column with weight |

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
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxHeight
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.layout.width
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
                    WeightVsFlexDemo(
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@Composable
fun WeightBar(label: String, weight: Float, color: Color, modifier: Modifier = Modifier) {
    Box(
        modifier = modifier
            .weight(weight)
            .fillMaxHeight()
            .background(color),
        contentAlignment = Alignment.Center
    ) {
        Text(label, color = Color.White, style = MaterialTheme.typography.labelMedium)
    }
}

@Composable
fun WeightVsFlexDemo(modifier: Modifier = Modifier) {
    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(16.dp),
        verticalArrangement = androidx.compose.foundation.layout.Arrangement.spacedBy(20.dp)
    ) {
        Text("weight vs flex", style = MaterialTheme.typography.headlineSmall)
        Text(
            "weight(1f) = flex: 1. Must be inside Row or Column scope.",
            style = MaterialTheme.typography.bodyMedium
        )

        Text("Row: fixed sidebar + weight 1:2", style = MaterialTheme.typography.titleSmall)
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .height(60.dp)
        ) {
            Box(
                Modifier
                    .size(60.dp)
                    .background(Color(0xFFE53935)),
                contentAlignment = Alignment.Center
            ) {
                Text("60", color = Color.White, style = MaterialTheme.typography.labelSmall)
            }
            WeightBar("flex:1", 1f, Color(0xFF43A047))
            WeightBar("flex:2", 2f, Color(0xFF1E88E5))
        }

        Text("Column: header + weighted body + footer", style = MaterialTheme.typography.titleSmall)
        Column(
            modifier = Modifier
                .fillMaxWidth()
                .height(200.dp)
        ) {
            Box(
                Modifier
                    .fillMaxWidth()
                    .height(40.dp)
                    .background(MaterialTheme.colorScheme.primaryContainer),
                contentAlignment = Alignment.Center
            ) {
                Text("Header (fixed 40dp)")
            }
            Box(
                Modifier
                    .weight(1f)
                    .fillMaxWidth()
                    .background(MaterialTheme.colorScheme.secondaryContainer),
                contentAlignment = Alignment.Center
            ) {
                Text("Body (weight 1f — fills remaining)")
            }
            Box(
                Modifier
                    .fillMaxWidth()
                    .height(40.dp)
                    .background(MaterialTheme.colorScheme.tertiaryContainer),
                contentAlignment = Alignment.Center
            ) {
                Text("Footer (fixed 40dp)")
            }
        }

        Text("Three equal columns (weight 1f each)", style = MaterialTheme.typography.titleSmall)
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .height(50.dp)
        ) {
            WeightBar("1/3", 1f, Color(0xFF8E24AA))
            WeightBar("1/3", 1f, Color(0xFF00897B))
            WeightBar("1/3", 1f, Color(0xFFF4511E))
        }
    }
}

@Preview(showBackground = true)
@Composable
private fun WeightVsFlexDemoPreview() {
    RNComposeWorkbookTheme {
        WeightVsFlexDemo()
    }
}
```

## 8. How to Run

1. Replace `MainActivity.kt` with the code above.
2. Fix package and theme import.
3. Run on emulator or device.

## 9. Expected Output

Three layout demos: a row with fixed sidebar and 1:2 weighted bars, a column with fixed header/footer and weighted body, and three equal-weight columns.

## 10. Practice Task

Build a classic RN-style layout: `Row` with a sidebar (`width(80.dp)`) and a `Column` with `weight(1f)` containing two weighted sections (`weight(1f)` and `weight(2f)`).

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified code here.
```

### What I Changed

- 

## 12. Screenshot Proof

Screenshot showing the 1:2 weight row and the header/body/footer column.

Suggested filename: `05-04-weight-vs-flex.png`

## 13. Common Mistakes

- **Using weight outside Row/Column:** Causes compile error—weight requires scope.
- **Forgetting fillMaxHeight/Width on weighted child:** Weight sets main axis; fill the cross axis explicitly.
- **Mixing weight with fillMaxWidth in Row:** Weighted child shouldn't also use fillMaxWidth.
- **Weight total > needed:** Weights are ratios, not absolute fractions—1f+2f = 1:2 ratio, not 33%/66%.

## 14. Summary

`Modifier.weight()` is Compose's `flex`. It distributes remaining space proportionally among siblings in a Row or Column. Combine with `fillMaxHeight()` or `fillMaxWidth()` to stretch on the cross axis. Fixed-size siblings are measured first; weight fills what's left.
