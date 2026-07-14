# List Item Composable

## 1. Goal

Extract a reusable list row composable—Compose's equivalent of a separate `renderItem` component in React Native.

## 2. Why This Matters for React Native Developers

In RN you typically split `UserListItem.tsx` out of the screen file. Compose follows the same pattern: a dedicated `@Composable` for each row keeps `LazyColumn` readable and makes rows previewable and testable on their own.

## 3. React Native Mental Model

```tsx
function UserListItem({ user, onPress }: { user: User; onPress: () => void }) {
  return (
    <Pressable onPress={onPress} style={{ flexDirection: "row", padding: 12 }}>
      <Image source={{ uri: user.avatarUrl }} style={{ width: 40, height: 40 }} />
      <View>
        <Text>{user.name}</Text>
        <Text>{user.email}</Text>
      </View>
    </Pressable>
  );
}

// In screen:
<FlatList
  data={users}
  renderItem={({ item }) => (
    <UserListItem user={item} onPress={() => openProfile(item.id)} />
  )}
/>
```

## 4. Jetpack Compose Mental Model

```kotlin
@Composable
fun UserListItem(user: User, onClick: () -> Unit) {
    Row(Modifier.clickable(onClick = onClick).padding(12.dp)) {
        // avatar + texts
    }
}

// In screen:
LazyColumn {
    items(users, key = { it.id }) { user ->
        UserListItem(user = user, onClick = { openProfile(user.id) })
    }
}
```

Pass data and callbacks as parameters—same as RN props.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Row component | Separate `.tsx` file | `@Composable` function |
| Props | Function parameters | Function parameters |
| Press handling | `onPress` / `Pressable` | `onClick` / `clickable` |
| Preview | Storybook / Expo | `@Preview` on composable |
| Memoization | `React.memo` | `key` + stable params; `@Stable` types |
| Styles | StyleSheet | `Modifier` chain on row composable |
| Slot/content | `children` prop | Trailing lambda parameter |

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
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.material3.HorizontalDivider
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Surface
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme

data class Contact(val id: Int, val name: String, val role: String, val initial: String)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    ListItemComposableDemo(modifier = Modifier.padding(innerPadding))
                }
            }
        }
    }
}

private val demoContacts = listOf(
    Contact(1, "Alice Chen", "Designer", "A"),
    Contact(2, "Bob Smith", "Engineer", "B"),
    Contact(3, "Carol Diaz", "PM", "C"),
    Contact(4, "Dev Kumar", "Engineer", "D")
)

@Composable
fun ListItemComposableDemo(modifier: Modifier = Modifier) {
    var selectedId by remember { mutableStateOf<Int?>(null) }

    Column(modifier = modifier.fillMaxSize()) {
        Text(
            text = selectedId?.let { "Selected contact #$it" } ?: "Tap a contact",
            style = MaterialTheme.typography.titleMedium,
            modifier = Modifier.padding(16.dp)
        )
        LazyColumn(modifier = Modifier.fillMaxSize()) {
            items(demoContacts, key = { it.id }) { contact ->
                ContactListItem(
                    contact = contact,
                    selected = contact.id == selectedId,
                    onClick = { selectedId = contact.id }
                )
                HorizontalDivider()
            }
        }
    }
}

@Composable
fun ContactListItem(
    contact: Contact,
    selected: Boolean,
    onClick: () -> Unit,
    modifier: Modifier = Modifier
) {
    Row(
        modifier = modifier
            .fillMaxWidth()
            .clickable(onClick = onClick)
            .padding(horizontal = 16.dp, vertical = 12.dp),
        horizontalArrangement = Arrangement.spacedBy(12.dp),
        verticalAlignment = Alignment.CenterVertically
    ) {
        Surface(
            modifier = Modifier.size(44.dp),
            shape = CircleShape,
            color = if (selected) MaterialTheme.colorScheme.primary
            else MaterialTheme.colorScheme.primaryContainer
        ) {
            Row(
                modifier = Modifier.fillMaxSize(),
                horizontalArrangement = Arrangement.Center,
                verticalAlignment = Alignment.CenterVertically
            ) {
                Text(
                    text = contact.initial,
                    style = MaterialTheme.typography.titleMedium
                )
            }
        }
        Column(modifier = Modifier.weight(1f)) {
            Text(contact.name, style = MaterialTheme.typography.titleMedium)
            Text(contact.role, style = MaterialTheme.typography.bodyMedium)
        }
    }
}

@Preview(showBackground = true)
@Composable
private fun ContactListItemPreview() {
    RNComposeWorkbookTheme {
        ContactListItem(
            contact = demoContacts.first(),
            selected = true,
            onClick = {}
        )
    }
}

@Preview(showBackground = true)
@Composable
private fun ListItemComposableDemoPreview() {
    RNComposeWorkbookTheme {
        ListItemComposableDemo()
    }
}
```

## 8. How to Run

1. Paste into `MainActivity.kt`, fix package/theme.
2. Run on emulator or device.
3. Tap contacts and watch the header update.

## 9. Expected Output

A list of four contacts with circular initials, name, and role. Tapping a row highlights its avatar and updates the header to show the selected contact id.

## 10. Practice Task

Add a trailing `Icon` or `"›"` chevron to `ContactListItem`. Create a `@Preview` showing both selected and unselected states. Extract the avatar circle into a tiny `ContactAvatar` composable.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Capture the list with one contact selected (highlighted avatar) and the selection label visible at the top.

Suggested filename: `06-04-list-item-composable.png`

## 13. Common Mistakes

- **Inlining huge row UI inside `items {}`:** Extract a composable once rows exceed ~10 lines.
- **Passing entire NavController to row:** Pass lambdas like `onClick: () -> Unit` instead—keeps rows reusable.
- **Unstable lambda captures:** Prefer `onClick = { onContactClick(contact.id) }` from parent with stable references.
- **Skipping `@Preview` on row composables:** Previews speed up row UI iteration without running the full app.

## 14. Summary

A list row in Compose is just an `@Composable` function with parameters—directly analogous to a RN list item component used inside `renderItem`. Keep `LazyColumn` thin, pass data and callbacks in, and preview row composables independently.
