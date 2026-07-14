# Pull to Refresh

## 1. Goal

Add pull-to-refresh on a `LazyColumn`, mapping React Native's `RefreshControl` to Material 3's pull-to-refresh APIs.

## 2. Why This Matters for React Native Developers

Pull-to-refresh is a standard mobile pattern for feeds and inbox screens. RN wraps it with `refreshing` + `onRefresh` on `FlatList`. Compose Material 3 provides `pullToRefresh` modifier and `PullToRefreshBox` for the same behavior.

## 3. React Native Mental Model

```tsx
const [refreshing, setRefreshing] = useState(false);

const onRefresh = async () => {
  setRefreshing(true);
  await fetchData();
  setRefreshing(false);
};

<FlatList
  data={items}
  refreshControl={
    <RefreshControl refreshing={refreshing} onRefresh={onRefresh} />
  }
  renderItem={({ item }) => <Text>{item}</Text>}
/>
```

## 4. Jetpack Compose Mental Model

Track `isRefreshing` state, use `PullToRefreshBox` (Material 3) wrapping your `LazyColumn`, and call your reload logic in `onRefresh`.

```kotlin
var isRefreshing by remember { mutableStateOf(false) }

PullToRefreshBox(
    isRefreshing = isRefreshing,
    onRefresh = { /* reload */ }
) {
    LazyColumn { items(list) { ... } }
}
```

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Wrapper | `RefreshControl` on ScrollView/FlatList | `PullToRefreshBox` or `pullToRefresh` modifier |
| Refreshing flag | `refreshing` boolean | `isRefreshing` boolean |
| Callback | `onRefresh` | `onRefresh` lambda |
| Indicator | Platform default | `PullToRefreshDefaults.Indicator` |
| Async reload | async function in handler | `LaunchedEffect` or coroutine in handler |
| List inside | FlatList | LazyColumn inside the box |

## 6. Code Practice Setup

- **File:** Replace `MainActivity.kt` in your local Compose project.
- **Package:** `com.example.rncomposeworkbook`.
- **Dependencies:** Material 3 (1.2+ for `PullToRefreshBox`). Ensure your Compose BOM is recent—Android Studio's Empty Compose Activity template usually includes this.
- **Action:** Paste Section 7 code, fix package/theme, then **Run**.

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
import androidx.compose.material3.ExperimentalMaterial3Api
import androidx.compose.material3.HorizontalDivider
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.material3.pulltorefresh.PullToRefreshBox
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.rememberCoroutineScope
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme
import kotlinx.coroutines.delay
import kotlinx.coroutines.launch

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    PullToRefreshDemo(modifier = Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun PullToRefreshDemo(modifier: Modifier = Modifier) {
    var refreshCount by remember { mutableIntStateOf(0) }
    var items by remember { mutableStateOf(generateItems(refreshCount)) }
    var isRefreshing by remember { mutableStateOf(false) }
    val scope = rememberCoroutineScope()

    PullToRefreshBox(
        isRefreshing = isRefreshing,
        onRefresh = {
            scope.launch {
                isRefreshing = true
                delay(1200)
                refreshCount++
                items = generateItems(refreshCount)
                isRefreshing = false
            }
        },
        modifier = modifier.fillMaxSize()
    ) {
        LazyColumn(modifier = Modifier.fillMaxSize()) {
            item {
                Text(
                    text = "Pull to Refresh",
                    style = MaterialTheme.typography.headlineSmall,
                    modifier = Modifier.padding(16.dp)
                )
                Text(
                    text = "Refresh count: $refreshCount — pull down to reload",
                    style = MaterialTheme.typography.bodyMedium,
                    modifier = Modifier.padding(horizontal = 16.dp, vertical = 8.dp)
                )
            }
            items(items, key = { it }) { item ->
                Text(
                    text = item,
                    modifier = Modifier
                        .fillMaxWidth()
                        .padding(horizontal = 16.dp, vertical = 12.dp)
                )
                HorizontalDivider()
            }
        }
    }
}

private fun generateItems(seed: Int): List<String> =
    List(8) { index -> "Item ${index + 1} (batch $seed)" }

@OptIn(ExperimentalMaterial3Api::class)
@Preview(showBackground = true)
@Composable
private fun PullToRefreshDemoPreview() {
    RNComposeWorkbookTheme {
        PullToRefreshDemo()
    }
}
```

## 8. How to Run

1. Paste into `MainActivity.kt`, fix package/theme.
2. Run on emulator or device (pull gesture works best on emulator with mouse drag or on a physical device).
3. Pull down on the list and release to trigger refresh.

## 9. Expected Output

A list of eight items labeled with a batch number. Pulling down shows the Material refresh indicator for ~1 second, then items reload with an incremented batch number and refresh count.

## 10. Practice Task

Add a timestamp line below the header that updates on each refresh. Disable pull-to-refresh while already refreshing (already handled by `isRefreshing`). Show a brief Snackbar after refresh completes.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Capture the list mid-refresh with the pull indicator visible, and a second shot showing updated batch numbers.

Suggested filenames: `06-06-pull-to-refresh-indicator.png`, `06-06-pull-to-refresh-done.png`

## 13. Common Mistakes

- **Forgetting `@OptIn(ExperimentalMaterial3Api::class)`:** Pull-to-refresh APIs may still require opt-in on some BOM versions.
- **Not setting `isRefreshing = false` after load:** Indicator spins forever.
- **Wrapping Column instead of LazyColumn:** Pull-to-refresh works but long lists should still use `LazyColumn`.
- **Blocking the main thread:** Use coroutines/`delay` for network—never `Thread.sleep` on main.

## 14. Summary

Material 3's `PullToRefreshBox` wraps your `LazyColumn` the way `RefreshControl` wraps RN lists. Track `isRefreshing`, reload data in `onRefresh`, and always clear the refreshing flag when done. Pair with keys and proper list states for production-ready feeds.
