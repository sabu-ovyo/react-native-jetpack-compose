# Scrollable Column

## 1. Goal

Learn how to make content scrollable in Compose using `verticalScroll` and `rememberScrollState`—equivalent to React Native's `ScrollView`—and understand when to use scroll vs `LazyColumn`.

## 2. Why This Matters for React Native Developers

When content exceeds screen height, you wrap it in `ScrollView`. Compose uses `Modifier.verticalScroll()` on a Column for the same effect. For long lists (100+ items), you'll use `LazyColumn` later—but scroll modifier is perfect for forms and short content pages.

## 3. React Native Mental Model

```tsx
<ScrollView contentContainerStyle={{ padding: 16 }}>
  <Text>Section 1</Text>
  <Text>Section 2</Text>
  {/* ... many items ... */}
</ScrollView>
```

ScrollView renders all children at once. Good for forms; bad for huge lists.

## 4. Jetpack Compose Mental Model

```kotlin
val scrollState = rememberScrollState()

Column(
    modifier = Modifier
        .verticalScroll(scrollState)
        .padding(16.dp)
) {
    Text("Section 1")
    Text("Section 2")
    // ... many items ...
}
```

`rememberScrollState()` preserves scroll position across recompositions. Apply `verticalScroll` to the Column modifier.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Vertical scroll | `<ScrollView>` | `Modifier.verticalScroll()` |
| Horizontal scroll | `<ScrollView horizontal>` | `Modifier.horizontalScroll()` |
| Scroll state | Internal / ref | `rememberScrollState()` |
| Scroll to position | `scrollTo({ y: 100 })` | `scrollState.animateScrollTo(100)` |
| Content padding | `contentContainerStyle` | `Modifier.padding()` on Column |
| Long lists | `<FlatList>` | `LazyColumn` (separate topic) |
| Scroll indicators | Platform default | Platform default (automatic) |
| Nested scroll | Problematic | Also problematic—avoid nesting |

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
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.verticalScroll
import androidx.compose.material3.Button
import androidx.compose.material3.Card
import androidx.compose.material3.CardDefaults
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.rememberCoroutineScope
import androidx.compose.ui.Modifier
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme
import kotlinx.coroutines.launch

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    ScrollableColumnDemo(
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@Composable
fun ScrollableColumnDemo(modifier: Modifier = Modifier) {
    val scrollState = rememberScrollState()
    val scope = rememberCoroutineScope()

    Column(modifier = modifier.fillMaxSize()) {
        Column(
            modifier = Modifier
                .weight(1f)
                .verticalScroll(scrollState)
                .padding(16.dp),
            verticalArrangement = Arrangement.spacedBy(12.dp)
        ) {
            Text("Scrollable Column", style = MaterialTheme.typography.headlineSmall)
            Text(
                "verticalScroll + rememberScrollState = ScrollView",
                style = MaterialTheme.typography.bodyMedium
            )

            repeat(15) { index ->
                Card(
                    modifier = Modifier.fillMaxWidth(),
                    elevation = CardDefaults.cardElevation(defaultElevation = 2.dp)
                ) {
                    Column(modifier = Modifier.padding(16.dp)) {
                        Text(
                            "Item ${index + 1}",
                            style = MaterialTheme.typography.titleMedium
                        )
                        Text(
                            "This is scrollable content item number ${index + 1}. " +
                                "Scroll down to see more items and the scroll-to-top button.",
                            style = MaterialTheme.typography.bodySmall
                        )
                    }
                }
            }

            Text(
                "🎉 You reached the bottom!",
                style = MaterialTheme.typography.titleLarge,
                modifier = Modifier.padding(vertical = 16.dp)
            )
        }

        Button(
            onClick = {
                scope.launch { scrollState.animateScrollTo(0) }
            },
            modifier = Modifier
                .fillMaxWidth()
                .padding(16.dp)
        ) {
            Text("Scroll to Top (animateScrollTo)")
        }
    }
}

@Preview(showBackground = true)
@Composable
private fun ScrollableColumnDemoPreview() {
    RNComposeWorkbookTheme {
        ScrollableColumnDemo()
    }
}
```

## 8. How to Run

1. Replace `MainActivity.kt` with the code above.
2. Fix package and theme import.
3. Run on emulator or device.

## 9. Expected Output

A scrollable list of 15 cards with a fixed "Scroll to Top" button at the bottom. Scrolling down reveals all items and a "You reached the bottom!" message. Tapping the button smoothly scrolls back to the top.

## 10. Practice Task

Add a `Text` at the top showing current scroll position: `"Scroll: ${scrollState.value}px"`. Hint: reading `scrollState.value` during composition will cause recomposition on scroll—that's expected here.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified code here.
```

### What I Changed

- 

## 12. Screenshot Proof

Screenshot showing scrolled content (not at the top) with multiple cards visible.

Suggested filename: `05-08-scrollable-column.png`

## 13. Common Mistakes

- **verticalScroll on LazyColumn:** Never combine—use one or the other.
- **Missing fillMaxSize/weight:** Scroll won't work if Column has unbounded height.
- **Nesting scrollable containers:** Causes scroll conflicts—same as RN.
- **Using verticalScroll for 1000+ items:** Use `LazyColumn` for performance.

## 14. Summary

`Modifier.verticalScroll(rememberScrollState())` on a Column is Compose's ScrollView. Use it for forms and moderate content. Control scroll position programmatically with `scrollState.animateScrollTo()`. For long lists, switch to `LazyColumn`.
