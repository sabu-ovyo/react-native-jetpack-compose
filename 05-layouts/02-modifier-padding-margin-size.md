# Modifier: Padding, Margin, Size

## 1. Goal

Master Compose sizing and spacing modifiers—`padding`, `size`, `fillMaxWidth`, `fillMaxSize`—and understand how they differ from React Native's margin/padding model where margin is a separate concept.

## 2. Why This Matters for React Native Developers

React Native separates margin (outside) and padding (inside) in style objects. Compose has no margin modifier—spacing between siblings uses `padding` on the element or `Arrangement.spacedBy` / `Spacer` on the parent. Getting this right prevents layout bugs.

## 3. React Native Mental Model

```tsx
<View style={{ margin: 16, padding: 12, width: 200, height: 100 }}>
  <Text>Content</Text>
</View>

<View style={{ flex: 1, width: "100%" }}>
  <Text>Full width child</Text>
</View>
```

Margin pushes away from siblings; padding insets content; width/height set explicit dimensions.

## 4. Jetpack Compose Mental Model

```kotlin
Box(
    modifier = Modifier
        .padding(16.dp)       // outer spacing (acts like margin)
        .size(200.dp, 100.dp) // explicit size
        .padding(12.dp)       // inner spacing (content inset)
) {
    Text("Content")
}

Text(
    "Full width",
    modifier = Modifier.fillMaxWidth()
)
```

Compose applies padding inside-out in the modifier chain. No separate margin—use outer padding or parent spacing.

## 5. React Native vs Jetpack Compose Comparison

| React Native | Jetpack Compose | Notes |
|---|---|---|
| `margin: 16` | Outer `Modifier.padding(16.dp)` | Or parent `spacedBy` / `Spacer` |
| `padding: 12` | Inner `Modifier.padding(12.dp)` | Later in modifier chain |
| `width: 200` | `Modifier.width(200.dp)` | |
| `height: 100` | `Modifier.height(100.dp)` | |
| `width: '100%'` | `Modifier.fillMaxWidth()` | |
| `flex: 1` | `Modifier.fillMaxSize()` or `weight(1f)` | Context-dependent |
| `minHeight` | `Modifier.heightIn(min = 48.dp)` | |
| Percentage width | `Modifier.fillMaxWidth(0.5f)` | Fraction of parent |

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
                    PaddingSizeDemo(
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@Composable
fun PaddingSizeDemo(modifier: Modifier = Modifier) {
    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp)
    ) {
        Text("Modifier: Padding, Margin, Size", style = MaterialTheme.typography.headlineSmall)
        Text(
            "Compose has no margin modifier — use outer padding or parent spacing.",
            style = MaterialTheme.typography.bodyMedium
        )

        // Outer padding (margin-like) + size + inner padding
        Text("Outer padding + size + inner padding:", style = MaterialTheme.typography.titleSmall)
        Box(
            modifier = Modifier
                .padding(8.dp) // margin-like outer spacing
                .size(200.dp, 80.dp)
                .background(MaterialTheme.colorScheme.primaryContainer)
                .padding(12.dp) // inner content padding
                .border(2.dp, MaterialTheme.colorScheme.primary),
            contentAlignment = Alignment.Center
        ) {
            Text("Content area")
        }

        // fillMaxWidth
        Text("fillMaxWidth():", style = MaterialTheme.typography.titleSmall)
        Box(
            modifier = Modifier
                .fillMaxWidth()
                .height(48.dp)
                .background(MaterialTheme.colorScheme.secondaryContainer),
            contentAlignment = Alignment.Center
        ) {
            Text("100% parent width")
        }

        // fillMaxWidth with fraction
        Text("fillMaxWidth(0.6f):", style = MaterialTheme.typography.titleSmall)
        Box(
            modifier = Modifier
                .fillMaxWidth(0.6f)
                .height(48.dp)
                .background(MaterialTheme.colorScheme.tertiaryContainer)
                .align(Alignment.CenterHorizontally),
            contentAlignment = Alignment.Center
        ) {
            Text("60% width")
        }

        // Explicit width
        Text("width(120.dp):", style = MaterialTheme.typography.titleSmall)
        Box(
            modifier = Modifier
                .width(120.dp)
                .height(40.dp)
                .background(MaterialTheme.colorScheme.errorContainer),
            contentAlignment = Alignment.Center
        ) {
            Text("Fixed")
        }
    }
}

@Preview(showBackground = true)
@Composable
private fun PaddingSizeDemoPreview() {
    RNComposeWorkbookTheme {
        PaddingSizeDemo()
    }
}
```

## 8. How to Run

1. Replace `MainActivity.kt` with the code above.
2. Fix package and theme import.
3. Run on emulator or device.

## 9. Expected Output

A screen demonstrating four sizing/spacing patterns: a box with outer/inner padding, a full-width bar, a 60%-width bar centered horizontally, and a fixed-width box.

## 10. Practice Task

Create a row of three equal-width boxes using `Modifier.weight(1f)` inside a `Row` with `fillMaxWidth()`. Add 8.dp padding between them using outer padding on each box.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified code here.
```

### What I Changed

- 

## 12. Screenshot Proof

Screenshot showing all sizing demo boxes with visible padding differences.

Suggested filename: `05-02-modifier-padding-margin-size.png`

## 13. Common Mistakes

- **Expecting a margin modifier:** Use outer padding, `Spacer`, or `Arrangement.spacedBy`.
- **Wrong padding order in chain:** Outer padding before size, inner padding after background.
- **Using px instead of dp:** Always `dp` for layout, `sp` for text size.
- **fillMaxSize inside unbounded parent:** Can cause infinite constraint errors.

## 14. Summary

Compose handles spacing and sizing through modifier chains. There is no margin modifier—outer padding or parent spacing replaces it. Use `size`, `width`, `height`, `fillMaxWidth`, and `fillMaxSize` for dimensions, and remember modifier order affects the result.
