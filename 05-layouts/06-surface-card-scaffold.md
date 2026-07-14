# Surface, Card, Scaffold

## 1. Goal

Learn how Material 3 `Scaffold`, `Surface`, and `Card` composables provide structured screen layouts—similar to React Native Paper's scaffold and card components—with slots for app bars, content, and floating actions.

## 2. Why This Matters for React Native Developers

Most RN apps use a consistent screen structure: header, body, maybe a FAB. Compose's `Scaffold` handles system insets, app bar placement, and FAB positioning automatically. `Card` and `Surface` provide elevated containers like Paper's `<Card>`.

## 3. React Native Mental Model

```tsx
import { Card } from "react-native-paper";

function Screen() {
  return (
    <View style={{ flex: 1 }}>
      <Appbar.Header><Appbar.Content title="My App" /></Appbar.Header>
      <ScrollView style={{ flex: 1, padding: 16 }}>
        <Card>
          <Card.Content>
            <Text>Card content here</Text>
          </Card.Content>
        </Card>
      </ScrollView>
      <FAB icon="plus" onPress={() => {}} />
    </View>
  );
}
```

## 4. Jetpack Compose Mental Model

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun Screen() {
    Scaffold(
        topBar = { TopAppBar(title = { Text("My App") }) },
        floatingActionButton = { FloatingActionButton(onClick = {}) { Icon(...) } }
    ) { innerPadding ->
        Column(Modifier.padding(innerPadding).padding(16.dp)) {
            Card { Text("Card content here", Modifier.padding(16.dp)) }
        }
    }
}
```

`Scaffold` provides `innerPadding` for safe content placement. `Card` adds elevation and shape.

## 5. React Native vs Jetpack Compose Comparison

| React Native (Paper) | Jetpack Compose Material 3 |
|---|---|
| `<Appbar.Header>` | `TopAppBar` in `Scaffold.topBar` |
| Screen wrapper View | `Scaffold` |
| `<Card>` | `Card` |
| `<Surface>` | `Surface` |
| `<FAB>` | `FloatingActionButton` in `Scaffold.floatingActionButton` |
| Safe area padding | `Scaffold` innerPadding + WindowInsets |
| Bottom nav | `Scaffold.bottomBar` |
| `flex: 1` body | Content inside Scaffold lambda |

## 6. Code Practice Setup

- **File:** Replace entire `MainActivity.kt`.
- **Package:** `com.example.rncomposeworkbook`.
- **Action:** Paste Section 7, fix package/theme, click **Run**.

## 7. Copy-Paste Working Code

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import android.widget.Toast
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Add
import androidx.compose.material3.Card
import androidx.compose.material3.CardDefaults
import androidx.compose.material3.ExperimentalMaterial3Api
import androidx.compose.material3.FloatingActionButton
import androidx.compose.material3.Icon
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Surface
import androidx.compose.material3.Text
import androidx.compose.material3.TopAppBar
import androidx.compose.material3.TopAppBarDefaults
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                SurfaceCardScaffoldDemo()
            }
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun SurfaceCardScaffoldDemo() {
    val context = LocalContext.current

    Scaffold(
        modifier = Modifier.fillMaxSize(),
        topBar = {
            TopAppBar(
                title = { Text("Surface, Card, Scaffold") },
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = MaterialTheme.colorScheme.primaryContainer,
                    titleContentColor = MaterialTheme.colorScheme.onPrimaryContainer
                )
            )
        },
        floatingActionButton = {
            FloatingActionButton(
                onClick = {
                    Toast.makeText(context, "FAB clicked!", Toast.LENGTH_SHORT).show()
                }
            ) {
                Icon(Icons.Default.Add, contentDescription = "Add")
            }
        }
    ) { innerPadding ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(innerPadding)
                .padding(16.dp),
            verticalArrangement = Arrangement.spacedBy(16.dp)
        ) {
            Text(
                text = "Scaffold provides topBar, FAB, and innerPadding automatically.",
                style = MaterialTheme.typography.bodyMedium
            )

            Card(
                modifier = Modifier.fillMaxWidth(),
                elevation = CardDefaults.cardElevation(defaultElevation = 4.dp),
                colors = CardDefaults.cardColors(
                    containerColor = MaterialTheme.colorScheme.surfaceVariant
                )
            ) {
                Column(modifier = Modifier.padding(16.dp)) {
                    Text("Card Title", style = MaterialTheme.typography.titleLarge)
                    Text(
                        "Cards add elevation and rounded corners — like RN Paper Card.",
                        style = MaterialTheme.typography.bodyMedium
                    )
                }
            }

            Surface(
                modifier = Modifier.fillMaxWidth(),
                color = MaterialTheme.colorScheme.secondaryContainer,
                shape = MaterialTheme.shapes.medium,
                shadowElevation = 2.dp
            ) {
                Text(
                    text = "Surface is a flat container with color and shape — simpler than Card.",
                    modifier = Modifier.padding(16.dp),
                    style = MaterialTheme.typography.bodyMedium
                )
            }

            Card(
                modifier = Modifier.fillMaxWidth(),
                onClick = {
                    Toast.makeText(context, "Card tapped!", Toast.LENGTH_SHORT).show()
                }
            ) {
                Text(
                    text = "Clickable Card — tap me!",
                    modifier = Modifier.padding(16.dp),
                    style = MaterialTheme.typography.titleMedium
                )
            }
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Preview(showBackground = true)
@Composable
private fun SurfaceCardScaffoldDemoPreview() {
    RNComposeWorkbookTheme {
        SurfaceCardScaffoldDemo()
    }
}
```

## 8. How to Run

1. Replace `MainActivity.kt` with the code above.
2. Fix package and theme import.
3. Run on emulator or device.

## 9. Expected Output

A full screen structure with a top app bar, scrollable content area with two cards and a surface, and a floating action button. Tapping the FAB or clickable card shows a Toast.

## 10. Practice Task

Add a `bottomBar` to the Scaffold with a simple `NavigationBar` containing two items (Home and Settings). Use placeholder icons and show a Toast on selection.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified code here.
```

### What I Changed

- 

## 12. Screenshot Proof

Screenshot showing the Scaffold with top bar, cards, surface, and FAB visible.

Suggested filename: `05-06-surface-card-scaffold.png`

## 13. Common Mistakes

- **Ignoring innerPadding:** Content overlaps the app bar or FAB without `Modifier.padding(innerPadding)`.
- **Nesting Scaffolds:** One Scaffold per screen—don't nest them.
- **Forgetting `@OptIn(ExperimentalMaterial3Api::class)`:** Required for Material 3 Scaffold/TopAppBar.
- **Using Surface when Card is better:** Cards provide standard elevation; Surface is for custom flat containers.

## 14. Summary

`Scaffold` structures your screen with top bar, bottom bar, and FAB slots plus automatic inset padding. `Card` provides elevated, clickable containers. `Surface` is a simpler colored/shaped container. Together they replace the View hierarchy and Paper components you use in React Native.
