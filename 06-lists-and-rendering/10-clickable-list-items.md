# Clickable List Items

## 1. Goal

Handle taps, long-press, and selection on list rows—combining `LazyColumn` with click modifiers and callbacks like `Pressable` in React Native.

## 2. Why This Matters for React Native Developers

Lists are rarely read-only. You navigate on tap, show context menus on long-press, and track selection in multi-select modes. RN uses `Pressable`/`TouchableOpacity` inside `renderItem`; Compose uses `Modifier.clickable`, `combinedClickable`, or Material `ListItem` with click handlers.

## 3. React Native Mental Model

```tsx
<FlatList
  data={messages}
  renderItem={({ item }) => (
    <Pressable
      onPress={() => navigation.navigate("Detail", { id: item.id })}
      onLongPress={() => setSelected(item.id)}
    >
      <Text>{item.subject}</Text>
    </Pressable>
  )}
/>
```

## 4. Jetpack Compose Mental Model

```kotlin
items(messages, key = { it.id }) { message ->
    MessageRow(
        message = message,
        onClick = { navController.navigate("detail/${message.id}") },
        onLongClick = { selectedId = message.id }
    )
}

@Composable
fun MessageRow(..., modifier: Modifier = Modifier) {
    Row(
        modifier = modifier
            .combinedClickable(onClick = onClick, onLongClick = onLongClick)
            .padding(16.dp)
    ) { ... }
}
```

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Tap | `onPress` / `Pressable` | `Modifier.clickable` / `onClick` |
| Long press | `onLongPress` | `combinedClickable(onLongClick = )` |
| Ripple feedback | Android ripple automatic | Material ripple via clickable |
| Disabled row | `disabled` on Pressable | `enabled = false` on clickable |
| Selected state | Style based on state | Pass `selected` boolean, change colors |
| Navigation on tap | `navigation.navigate` | `navController.navigate(route)` |
| Swipe actions | `Swipeable` / libraries | `SwipeToDismiss` / Material3 |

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
import androidx.compose.foundation.ExperimentalFoundationApi
import androidx.compose.foundation.combinedClickable
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.HorizontalDivider
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Surface
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme

data class Message(val id: Int, val subject: String, val preview: String)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    ClickableListDemo(modifier = Modifier.padding(innerPadding))
                }
            }
        }
    }
}

private val demoMessages = listOf(
    Message(1, "Welcome to Compose", "Tap to open, long-press to select"),
    Message(2, "LazyColumn patterns", "Keys, states, and clicks"),
    Message(3, "Forms next chapter", "TextField and validation"),
    Message(4, "Navigation coming", "NavHost and routes"),
    Message(5, "Practice daily", "Screenshot your progress")
)

@Composable
fun ClickableListDemo(modifier: Modifier = Modifier) {
    var selectedId by remember { mutableIntStateOf(-1) }
    var lastAction by remember { mutableStateOf("Tap a message") }

    Column(modifier = modifier.fillMaxSize()) {
        Surface(
            tonalElevation = 2.dp,
            modifier = Modifier.fillMaxWidth()
        ) {
            Column(modifier = Modifier.padding(16.dp)) {
                Text("Clickable List Items", style = MaterialTheme.typography.headlineSmall)
                Text(lastAction, style = MaterialTheme.typography.bodyMedium)
                if (selectedId > 0) {
                    Text(
                        "Long-press selected: #$selectedId",
                        style = MaterialTheme.typography.labelLarge
                    )
                }
            }
        }
        LazyColumn(modifier = Modifier.fillMaxSize()) {
            items(demoMessages, key = { it.id }) { message ->
                ClickableMessageRow(
                    message = message,
                    selected = message.id == selectedId,
                    onClick = {
                        lastAction = "Opened: ${message.subject}"
                    },
                    onLongClick = {
                        selectedId = message.id
                        lastAction = "Long-pressed: ${message.subject}"
                    }
                )
                HorizontalDivider()
            }
        }
    }
}

@OptIn(ExperimentalFoundationApi::class)
@Composable
fun ClickableMessageRow(
    message: Message,
    selected: Boolean,
    onClick: () -> Unit,
    onLongClick: () -> Unit,
    modifier: Modifier = Modifier
) {
    Surface(
        color = if (selected) MaterialTheme.colorScheme.primaryContainer
        else MaterialTheme.colorScheme.surface,
        modifier = modifier.fillMaxWidth()
    ) {
        Column(
            modifier = Modifier
                .combinedClickable(onClick = onClick, onLongClick = onLongClick)
                .padding(16.dp),
            verticalArrangement = Arrangement.spacedBy(4.dp)
        ) {
            Text(message.subject, style = MaterialTheme.typography.titleMedium)
            Text(message.preview, style = MaterialTheme.typography.bodyMedium)
        }
    }
}

@Preview(showBackground = true)
@Composable
private fun ClickableListDemoPreview() {
    RNComposeWorkbookTheme {
        ClickableListDemo()
    }
}
```

## 8. How to Run

1. Paste into `MainActivity.kt`, fix package/theme.
2. Run, tap rows to update the action label.
3. Long-press a row to select it (highlighted background).

## 9. Expected Output

An inbox-style list. Tap shows "Opened: …" in the header. Long-press highlights a row and shows "Long-pressed: …" with selected id.

## 10. Practice Task

Add double-tap handling with a custom detector or second long-press action. Disable click on one row (`enabled = false`). Navigate to a detail composable on tap using a simple `var showDetail by remember` state instead of NavHost.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Capture a row highlighted after long-press with the action text updated in the header.

Suggested filename: `06-10-clickable-list-items.png`

## 13. Common Mistakes

- **Clickable on Text instead of row container:** Small tap target—apply modifier to full row.
- **Missing `ExperimentalFoundationApi` for long click:** `combinedClickable` requires opt-in.
- **Nested clickables:** Button inside clickable row—use event propagation carefully.
- **Forgetting semantic role for accessibility:** Add `Modifier.semantics` or use Material `ListItem`.

## 14. Summary

Clickable lists combine `LazyColumn`, stable keys, and `clickable`/`combinedClickable` on row composables—same separation as `Pressable` inside `renderItem`. Pass navigation and selection lambdas from the screen; keep row composables dumb and reusable.
