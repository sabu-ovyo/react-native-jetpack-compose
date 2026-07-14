# Responsive Layout Basics

## 1. Goal

Learn basic responsive layout techniques in Compose—using screen width to switch between layouts, `BoxWithConstraints`, and window size classes—similar to React Native's `Dimensions`, `useWindowDimensions`, and conditional rendering for tablet vs phone.

## 2. Why This Matters for React Native Developers

RN apps often check screen width to switch from single-column to two-column layouts. Compose offers `BoxWithConstraints`, `LocalConfiguration`, and Material 3 window size classes for the same responsive patterns.

## 3. React Native Mental Model

```tsx
import { useWindowDimensions } from "react-native";

function ResponsiveScreen() {
  const { width } = useWindowDimensions();
  const isWide = width >= 600;

  return isWide ? (
    <View style={{ flexDirection: "row" }}>
      <Sidebar />
      <MainContent />
    </View>
  ) : (
    <View>
      <MainContent />
    </View>
  );
}
```

## 4. Jetpack Compose Mental Model

```kotlin
@Composable
fun ResponsiveScreen() {
    BoxWithConstraints(Modifier.fillMaxSize()) {
        val isWide = maxWidth >= 600.dp

        if (isWide) {
            Row {
                Sidebar(Modifier.weight(1f))
                MainContent(Modifier.weight(2f))
            }
        } else {
            MainContent()
        }
    }
}
```

`BoxWithConstraints` exposes `maxWidth`/`maxHeight` during composition for breakpoint decisions.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Get screen size | `useWindowDimensions()` | `BoxWithConstraints` or `LocalConfiguration` |
| Breakpoint check | `width >= 600` | `maxWidth >= 600.dp` |
| Conditional layout | Ternary / if-else in JSX | `if/else` in composable body |
| Tablet layout | Separate component tree | Separate composable branch |
| Orientation change | Re-render on dimension change | Recomposition on constraint change |
| Window size classes | Manual breakpoints | Material 3 `WindowWidthSizeClass` |
| Percentage layout | Percentage strings | `fillMaxWidth(fraction)` |

## 6. Code Practice Setup

- **File:** Replace entire `MainActivity.kt`.
- **Package:** `com.example.rncomposeworkbook`.
- **Action:** Paste Section 7, fix package/theme, click **Run**. Rotate or resize emulator to see layout switch.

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
import androidx.compose.foundation.layout.BoxWithConstraints
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxHeight
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Card
import androidx.compose.material3.CardDefaults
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
                    ResponsiveLayoutDemo(
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@Composable
fun SidebarPanel(modifier: Modifier = Modifier) {
    Box(
        modifier = modifier
            .background(MaterialTheme.colorScheme.primaryContainer)
            .padding(16.dp),
        contentAlignment = Alignment.TopStart
    ) {
        Column(verticalArrangement = Arrangement.spacedBy(8.dp)) {
            Text("Sidebar", style = MaterialTheme.typography.titleLarge)
            listOf("Dashboard", "Profile", "Settings").forEach { item ->
                Text("• $item", style = MaterialTheme.typography.bodyLarge)
            }
        }
    }
}

@Composable
fun MainPanel(modifier: Modifier = Modifier) {
    Column(
        modifier = modifier.padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        Text("Main Content", style = MaterialTheme.typography.titleLarge)
        repeat(3) { i ->
            Card(
                modifier = Modifier.fillMaxWidth(),
                colors = CardDefaults.cardColors(
                    containerColor = MaterialTheme.colorScheme.surfaceVariant
                )
            ) {
                Text(
                    "Content card ${i + 1}",
                    modifier = Modifier.padding(16.dp),
                    style = MaterialTheme.typography.bodyMedium
                )
            }
        }
    }
}

@Composable
fun ResponsiveLayoutDemo(modifier: Modifier = Modifier) {
    BoxWithConstraints(modifier = modifier.fillMaxSize()) {
        val isWide = maxWidth >= 600.dp

        Column {
            Text(
                text = "Responsive Layout Basics",
                modifier = Modifier.padding(16.dp),
                style = MaterialTheme.typography.headlineSmall
            )
            Text(
                text = "Width: ${maxWidth.value.toInt()}dp — " +
                    if (isWide) "Wide layout (≥600dp)" else "Compact layout (<600dp)",
                modifier = Modifier.padding(horizontal = 16.dp),
                style = MaterialTheme.typography.bodyMedium,
                color = MaterialTheme.colorScheme.primary
            )

            if (isWide) {
                Row(modifier = Modifier.fillMaxSize()) {
                    SidebarPanel(Modifier.weight(1f).fillMaxHeight())
                    MainPanel(Modifier.weight(2f).fillMaxHeight())
                }
            } else {
                MainPanel(Modifier.fillMaxSize())
            }
        }
    }
}

@Preview(showBackground = true, widthDp = 360)
@Composable
private fun ResponsiveCompactPreview() {
    RNComposeWorkbookTheme {
        ResponsiveLayoutDemo()
    }
}

@Preview(showBackground = true, widthDp = 840)
@Composable
private fun ResponsiveWidePreview() {
    RNComposeWorkbookTheme {
        ResponsiveLayoutDemo()
    }
}
```

## 8. How to Run

1. Replace `MainActivity.kt` with the code above.
2. Fix package and theme import.
3. Run on a phone emulator (compact layout) or tablet/foldable emulator (wide layout).
4. Check `@Preview` with different `widthDp` values in Android Studio Design panel.

## 9. Expected Output

**Compact (<600dp):** Single-column main content with three cards, no sidebar.

**Wide (≥600dp):** Two-column layout with sidebar on the left (1/3 width) and main content on the right (2/3 width). Width indicator text shows current breakpoint.

## 10. Practice Task

Add a third breakpoint at 840dp that shows three columns: sidebar, main, and a detail panel. Change the wide threshold text to reflect three tiers: Compact, Medium, Expanded.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified code here.
```

### What I Changed

- 

## 12. Screenshot Proof

Two screenshots or previews: one compact layout and one wide layout with sidebar visible.

Suggested filename: `05-09-responsive-layout-basics.png`

## 13. Common Mistakes

- **Using LocalConfiguration for precise layout:** Prefer `BoxWithConstraints` for layout decisions—it reflects actual available space.
- **Hardcoding pixel breakpoints:** Use `dp` breakpoints (600.dp) not px.
- **Not testing both orientations:** Landscape on phone may trigger wide layout unexpectedly.
- **Expensive layout in both branches:** Extract shared composables to avoid duplication.

## 14. Summary

Responsive Compose layouts use `BoxWithConstraints` to read available width and conditionally render different composable trees—just like checking `useWindowDimensions()` in React Native. Use dp-based breakpoints and test both compact and wide previews.
