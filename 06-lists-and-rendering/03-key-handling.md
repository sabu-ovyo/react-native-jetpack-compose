# Key Handling

## 1. Goal

Understand why list keys matter in Compose and how `key = { }` in `items()` maps to React Native's `keyExtractor`.

## 2. Why This Matters for React Native Developers

RN warns you when list keys are missing or unstable. Compose won't always warn loudly, but the same bugs appear: wrong row state, janky animations, and items showing stale data after reorder/filter. Stable keys are non-negotiable for dynamic lists.

## 3. React Native Mental Model

`keyExtractor` returns a unique, stable string per row. React uses keys to match old and new rows during reconciliation.

```tsx
<FlatList
  data={users}
  keyExtractor={(item) => item.id.toString()}
  renderItem={({ item }) => <UserRow user={item} />}
/>
```

Rule: never use array index as key if the list can reorder, insert, or delete.

## 4. Jetpack Compose Mental Model

Pass `key = { item -> ... }` to `items()`. Compose uses keys to preserve state and animate item changes correctly.

```kotlin
items(users, key = { it.id }) { user ->
    UserRow(user = user)
}
```

For lists without a natural ID, generate one when creating the data—not at render time.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Key API | `keyExtractor` prop | `key = { }` parameter on `items()` |
| Key type | String (typically) | Any stable, comparable value |
| Index as key | Discouraged for dynamic lists | Same—avoid for mutable lists |
| Item identity | React reconciliation | Compose lazy list item identity |
| Animated reorder | `LayoutAnimation` / libraries | Built-in item animations with correct keys |
| Unique key enforcement | Runtime warning in dev | Can crash or misbehave silently |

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
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.Button
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme

data class User(val id: Int, val name: String)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    KeyHandlingDemo(modifier = Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
fun KeyHandlingDemo(modifier: Modifier = Modifier) {
    var users by remember {
        mutableStateOf(
            listOf(
                User(1, "Alice"),
                User(2, "Bob"),
                User(3, "Carol")
            )
        )
    }

    LazyColumn(
        modifier = modifier.fillMaxSize().padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        item {
            Text(
                text = "Key Handling",
                style = MaterialTheme.typography.headlineSmall
            )
            Text(
                text = "Tap Shuffle — row state stays with the correct user because of stable keys.",
                style = MaterialTheme.typography.bodyMedium,
                modifier = Modifier.padding(vertical = 8.dp)
            )
            Button(onClick = { users = users.shuffled() }) {
                Text("Shuffle list")
            }
        }

        items(users, key = { it.id }) { user ->
            UserRowWithLocalState(user = user)
        }
    }
}

@Composable
fun UserRowWithLocalState(user: User) {
    var expanded by remember { mutableStateOf(false) }

    Row(
        modifier = Modifier
            .fillMaxWidth()
            .padding(8.dp),
        horizontalArrangement = Arrangement.SpaceBetween,
        verticalAlignment = Alignment.CenterVertically
    ) {
        ColumnText(user = user, expanded = expanded)
        Button(onClick = { expanded = !expanded }) {
            Text(if (expanded) "Collapse" else "Expand")
        }
    }
}

@Composable
private fun ColumnText(user: User, expanded: Boolean) {
    androidx.compose.foundation.layout.Column {
        Text(user.name, style = MaterialTheme.typography.titleMedium)
        if (expanded) {
            Text("ID: ${user.id}", style = MaterialTheme.typography.bodySmall)
        }
    }
}

@Preview(showBackground = true)
@Composable
private fun KeyHandlingDemoPreview() {
    RNComposeWorkbookTheme {
        KeyHandlingDemo()
    }
}
```

## 8. How to Run

1. Paste the code into `MainActivity.kt`.
2. Fix package and theme imports.
3. Run the app, expand a row, then tap **Shuffle list**.
4. Confirm the expanded state stays with the same user name.

## 9. Expected Output

Three user rows with Expand/Collapse buttons. After shuffling, whichever row you expanded still shows its detail under the correct name—because keys are tied to `user.id`.

## 10. Practice Task

Remove the `key = { it.id }` parameter, rerun, and observe how expanded state "jumps" to different names after shuffle. Add it back. Then add a **Remove** button that deletes a user by id and confirm remaining rows keep their state.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Show one row expanded, then a second screenshot after shuffling with the same row still expanded under the correct name.

Suggested filenames: `06-03-key-handling-before.png`, `06-03-key-handling-after-shuffle.png`

## 13. Common Mistakes

- **Using list index as key:** After delete/reorder, state attaches to the wrong item.
- **Using non-unique keys:** Duplicate keys cause runtime exceptions or undefined behavior.
- **Generating keys in the composable:** `key = { UUID.randomUUID() }` defeats the purpose entirely.
- **Forgetting keys on `itemsIndexed`:** Use `key = { _, item -> item.id }` with the indexed overload.

## 14. Summary

`key = { }` in Compose `items()` is your `keyExtractor`. Use stable, unique identifiers from your data model—never random or index-based keys for mutable lists. Correct keys preserve per-row state and make list updates predictable.
