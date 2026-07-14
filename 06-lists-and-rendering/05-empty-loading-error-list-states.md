# Empty, Loading, Error List States

## 1. Goal

Render empty, loading, and error UI states around a list—the Compose equivalent of conditional rendering before or instead of `FlatList`.

## 2. Why This Matters for React Native Developers

Real lists rarely jump straight to data. You show spinners while fetching, empty states when the array is empty, and error messages on failure. In RN you typically branch in the screen component; Compose uses the same pattern with `when` on a sealed UI state.

## 3. React Native Mental Model

```tsx
function UserListScreen() {
  const { data, loading, error } = useUsers();

  if (loading) return <ActivityIndicator />;
  if (error) return <Text>Error: {error.message}</Text>;
  if (!data.length) return <Text>No users yet</Text>;

  return (
    <FlatList
      data={data}
      renderItem={({ item }) => <UserRow user={item} />}
    />
  );
}
```

## 4. Jetpack Compose Mental Model

Model state as a sealed class or enum, then branch with `when` before rendering `LazyColumn`.

```kotlin
when (uiState) {
    is ListUiState.Loading -> CircularProgressIndicator()
    is ListUiState.Error -> Text(uiState.message)
    is ListUiState.Empty -> Text("No items")
    is ListUiState.Success -> LazyColumn { items(uiState.items) { ... } }
}
```

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Loading indicator | `ActivityIndicator` | `CircularProgressIndicator` |
| Empty state | Early return / conditional | `when` branch or `if (list.isEmpty())` |
| Error display | Error text / retry button | `Text` + `Button` in error branch |
| State modeling | `{ data, loading, error }` tuple | Sealed class / data class |
| Retry action | `onPress` on button | `onClick` lambda |
| List when success | `FlatList` with data | `LazyColumn` with `items()` |
| Simulated delay | `setTimeout` / fake API | `LaunchedEffect` + `delay()` |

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
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.Button
import androidx.compose.material3.CircularProgressIndicator
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme
import kotlinx.coroutines.delay

sealed interface ListUiState {
    data object Loading : ListUiState
    data object Empty : ListUiState
    data class Error(val message: String) : ListUiState
    data class Success(val items: List<String>) : ListUiState
}

enum class DemoScenario { Success, Empty, Error }

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    ListStatesDemo(modifier = Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
fun ListStatesDemo(modifier: Modifier = Modifier) {
    var scenario by remember { mutableStateOf(DemoScenario.Success) }
    var uiState by remember { mutableStateOf<ListUiState>(ListUiState.Loading) }

    LaunchedEffect(scenario) {
        uiState = ListUiState.Loading
        delay(800)
        uiState = when (scenario) {
            DemoScenario.Success -> ListUiState.Success(
                listOf("Kotlin", "Compose", "LazyColumn", "State")
            )
            DemoScenario.Empty -> ListUiState.Empty
            DemoScenario.Error -> ListUiState.Error("Network request failed")
        }
    }

    Column(
        modifier = modifier.fillMaxSize().padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        Text("List States Demo", style = MaterialTheme.typography.headlineSmall)
        RowOfScenarioButtons(scenario = scenario, onScenarioChange = { scenario = it })
        Box(modifier = Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
            ListContent(
                uiState = uiState,
                onRetry = { scenario = scenario }
            )
        }
    }
}

@Composable
private fun RowOfScenarioButtons(
    scenario: DemoScenario,
    onScenarioChange: (DemoScenario) -> Unit
) {
    androidx.compose.foundation.layout.Row(
        horizontalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        DemoScenario.entries.forEach { option ->
            Button(onClick = { onScenarioChange(option) }) {
                Text(if (scenario == option) "• ${option.name}" else option.name)
            }
        }
    }
}

@Composable
fun ListContent(uiState: ListUiState, onRetry: () -> Unit) {
    when (val state = uiState) {
        ListUiState.Loading -> {
            Column(horizontalAlignment = Alignment.CenterHorizontally) {
                CircularProgressIndicator()
                Text("Loading...", modifier = Modifier.padding(top = 12.dp))
            }
        }
        ListUiState.Empty -> {
            Column(horizontalAlignment = Alignment.CenterHorizontally) {
                Text("No items yet", style = MaterialTheme.typography.titleMedium)
                Text("Pull to refresh or check back later.")
            }
        }
        is ListUiState.Error -> {
            Column(horizontalAlignment = Alignment.CenterHorizontally) {
                Text("Error", style = MaterialTheme.typography.titleMedium)
                Text(state.message)
                Button(onClick = onRetry, modifier = Modifier.padding(top = 8.dp)) {
                    Text("Retry")
                }
            }
        }
        is ListUiState.Success -> {
            LazyColumn(modifier = Modifier.fillMaxSize()) {
                items(state.items, key = { it }) { item ->
                    Text(
                        text = item,
                        modifier = Modifier
                            .fillMaxWidth()
                            .padding(vertical = 12.dp)
                    )
                }
            }
        }
    }
}

@Preview(showBackground = true)
@Composable
private fun ListStatesDemoPreview() {
    RNComposeWorkbookTheme {
        ListStatesDemo()
    }
}
```

## 8. How to Run

1. Paste into `MainActivity.kt`, fix package/theme.
2. Run the app.
3. Tap **Success**, **Empty**, and **Error** buttons to cycle scenarios.
4. Watch loading spinner appear briefly before each final state.

## 9. Expected Output

Three scenario buttons at the top. **Success** shows a four-item list after a spinner. **Empty** shows a centered empty message. **Error** shows an error message with a **Retry** button.

## 10. Practice Task

Add a fourth scenario **SlowSuccess** with a 3-second delay. Show a skeleton placeholder (gray `Surface` boxes) instead of the spinner during loading. Add an icon or emoji to each state for quicker visual scanning.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Save three screenshots: loading spinner, empty state, and error state with Retry button.

Suggested filenames: `06-05-list-states-loading.png`, `06-05-list-states-empty.png`, `06-05-list-states-error.png`

## 13. Common Mistakes

- **Showing LazyColumn and spinner together:** Only one primary content branch should be visible.
- **Not resetting to Loading on retry:** Users expect feedback—set loading before re-fetching.
- **Empty check inside LazyColumn only:** Handle empty at the state level so you can show helpful CTA copy.
- **Mutable list in Success state:** Prefer immutable `List` snapshots for predictable recomposition.

## 14. Summary

List screens need loading, empty, error, and success branches—same as RN. Model them explicitly with a sealed class, use `when` to pick UI, and only show `LazyColumn` in the success path. `LaunchedEffect` simulates async fetch for practice; real apps swap in ViewModel + repository later.
