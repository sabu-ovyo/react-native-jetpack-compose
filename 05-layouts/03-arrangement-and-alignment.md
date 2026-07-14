# Arrangement and Alignment

## 1. Goal

Master `Arrangement` (main-axis distribution) and `Alignment` (cross-axis positioning) in Compose Column and Row—direct equivalents of Flexbox `justifyContent` and `alignItems`.

## 2. Why This Matters for React Native Developers

Misplacing items is the most common layout bug for RN developers learning Compose. Arrangement controls spacing along the main axis; alignment controls positioning on the cross axis. Getting these two right solves most layout problems.

## 3. React Native Mental Model

```tsx
<View style={{
  flexDirection: "row",
  justifyContent: "space-around",  // main axis
  alignItems: "flex-end",          // cross axis
  height: 120,
}}>
  <View style={{ height: 40, backgroundColor: "red" }} />
  <View style={{ height: 60, backgroundColor: "green" }} />
  <View style={{ height: 30, backgroundColor: "blue" }} />
</View>
```

## 4. Jetpack Compose Mental Model

```kotlin
Row(
    modifier = Modifier.height(120.dp),
    horizontalArrangement = Arrangement.SpaceAround, // main axis
    verticalAlignment = Alignment.Bottom              // cross axis
) {
    Box(Modifier.size(40.dp).background(Color.Red))
    Box(Modifier.size(60.dp).background(Color.Green))
    Box(Modifier.size(30.dp).background(Color.Blue))
}
```

In a Row, horizontal = main axis. In a Column, vertical = main axis.

## 5. React Native vs Jetpack Compose Comparison

| Flexbox | React Native | Compose Column | Compose Row |
|---|---|---|---|
| `justifyContent: 'flex-start'` | Main axis start | `Arrangement.Top` | `Arrangement.Start` |
| `justifyContent: 'center'` | Center | `Arrangement.Center` | `Arrangement.Center` |
| `justifyContent: 'space-between'` | Space between | `Arrangement.SpaceBetween` | `Arrangement.SpaceBetween` |
| `justifyContent: 'space-around'` | Space around | `Arrangement.SpaceAround` | `Arrangement.SpaceAround` |
| `alignItems: 'center'` | Cross center | `horizontalAlignment = Center` | `verticalAlignment = Center` |
| `alignItems: 'flex-end'` | Cross end | `horizontalAlignment = End` | `verticalAlignment = Bottom` |
| `gap: 8` | Gap | `Arrangement.spacedBy(8.dp)` | `Arrangement.spacedBy(8.dp)` |
| `alignSelf` | Per child | `Modifier.align()` | `Modifier.align()` |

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
import androidx.compose.foundation.layout.size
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
                    ArrangementAlignmentDemo(
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@Composable
fun ColorBox(size: Int, color: Color, label: String) {
    Box(
        modifier = Modifier
            .size(size.dp)
            .background(color),
        contentAlignment = Alignment.Center
    ) {
        Text(label, style = MaterialTheme.typography.labelSmall, color = Color.White)
    }
}

@Composable
fun ArrangementAlignmentDemo(modifier: Modifier = Modifier) {
    Column(
        modifier = modifier
            .fillMaxSize()
            .verticalScroll(rememberScrollState())
            .padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(20.dp)
    ) {
        Text("Arrangement and Alignment", style = MaterialTheme.typography.headlineSmall)

        Text("Row — SpaceBetween + Bottom align", style = MaterialTheme.typography.titleSmall)
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .height(80.dp)
                .border(1.dp, MaterialTheme.colorScheme.outline)
                .padding(4.dp),
            horizontalArrangement = Arrangement.SpaceBetween,
            verticalAlignment = Alignment.Bottom
        ) {
            ColorBox(30, Color(0xFFE53935), "S")
            ColorBox(50, Color(0xFF43A047), "M")
            ColorBox(40, Color(0xFF1E88E5), "L")
        }

        Text("Row — spacedBy(16.dp) + Center", style = MaterialTheme.typography.titleSmall)
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .height(80.dp)
                .border(1.dp, MaterialTheme.colorScheme.outline)
                .padding(4.dp),
            horizontalArrangement = Arrangement.spacedBy(16.dp, Alignment.CenterHorizontally),
            verticalAlignment = Alignment.CenterVertically
        ) {
            ColorBox(30, Color(0xFFE53935), "A")
            ColorBox(50, Color(0xFF43A047), "B")
            ColorBox(40, Color(0xFF1E88E5), "C")
        }

        Text("Column — SpaceEvenly + CenterHorizontally", style = MaterialTheme.typography.titleSmall)
        Column(
            modifier = Modifier
                .fillMaxWidth()
                .height(160.dp)
                .border(1.dp, MaterialTheme.colorScheme.outline)
                .padding(4.dp),
            verticalArrangement = Arrangement.SpaceEvenly,
            horizontalAlignment = Alignment.CenterHorizontally
        ) {
            ColorBox(30, Color(0xFFE53935), "1")
            ColorBox(40, Color(0xFF43A047), "2")
            ColorBox(30, Color(0xFF1E88E5), "3")
        }

        Text("alignSelf via Modifier.align in Row", style = MaterialTheme.typography.titleSmall)
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .height(80.dp)
                .border(1.dp, MaterialTheme.colorScheme.outline)
                .padding(4.dp),
            horizontalArrangement = Arrangement.spacedBy(8.dp)
        ) {
            Box(Modifier.align(Alignment.Top)) {
                ColorBox(30, Color(0xFFE53935), "Top")
            }
            Box(Modifier.align(Alignment.CenterVertically)) {
                ColorBox(50, Color(0xFF43A047), "Mid")
            }
            Box(Modifier.align(Alignment.Bottom)) {
                ColorBox(30, Color(0xFF1E88E5), "Bot")
            }
        }
    }
}

@Preview(showBackground = true)
@Composable
private fun ArrangementAlignmentDemoPreview() {
    RNComposeWorkbookTheme {
        ArrangementAlignmentDemo()
    }
}
```

## 8. How to Run

1. Replace `MainActivity.kt` with the code above.
2. Fix package and theme import.
3. Run on emulator or device.

## 9. Expected Output

A scrollable screen with four demo rows/columns showing different arrangement and alignment combinations with colored boxes of varying sizes positioned accordingly.

## 10. Practice Task

Create a Column with `Arrangement.Center` and `horizontalAlignment = Alignment.Start` containing three text items. Then recreate the same layout using a Column with default arrangement but `Modifier.align(Alignment.CenterStart)` on each child.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified code here.
```

### What I Changed

- 

## 12. Screenshot Proof

Screenshot showing at least two arrangement demos with visibly different box positions.

Suggested filename: `05-03-arrangement-and-alignment.png`

## 13. Common Mistakes

- **Using Column arrangement on a Row:** Row uses `horizontalArrangement` and `verticalAlignment`.
- **Forgetting main vs cross axis swap:** Column main = vertical; Row main = horizontal.
- **SpaceBetween with one child:** Has no visible effect with a single child.
- **Alignment.CenterHorizontally on a full-width Row child:** Has no effect if child already fills width.

## 14. Summary

Arrangement distributes children along the main axis (like `justifyContent`). Alignment positions them on the cross axis (like `alignItems`). In Row: horizontal = main; in Column: vertical = main. Per-child override uses `Modifier.align()`.
