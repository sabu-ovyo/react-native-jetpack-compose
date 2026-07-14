# Material 3 Basics

## 1. Goal

Learn how Material 3 theming in Compose provides pre-built components (`Button`, `Card`, `TopAppBar`) and design tokens (colors, typography) similar to using a UI library in React Native.

## 2. Why This Matters for React Native Developers

React Native has no built-in design system—you often use React Native Paper or custom components. Android Compose projects ship with Material 3, giving you polished buttons, cards, and color schemes out of the box.

## 3. React Native Mental Model

```tsx
import { Button, Card, Title, Paragraph } from "react-native-paper";

function MaterialScreen() {
  return (
    <Card style={{ margin: 16 }}>
      <Card.Content>
        <Title>Welcome</Title>
        <Paragraph>This uses React Native Paper (Material Design).</Paragraph>
        <Button mode="contained" onPress={() => {}}>
          Get Started
        </Button>
      </Card.Content>
    </Card>
  );
}
```

You opt into a Material library. Colors and typography come from a theme provider.

## 4. Jetpack Compose Mental Model

```kotlin
@Composable
fun MaterialScreen() {
    Card(modifier = Modifier.padding(16.dp)) {
        Column(modifier = Modifier.padding(16.dp)) {
            Text("Welcome", style = MaterialTheme.typography.titleLarge)
            Text(
                "This uses Material 3 built into Compose.",
                style = MaterialTheme.typography.bodyMedium
            )
            Button(onClick = { }) {
                Text("Get Started")
            }
        }
    }
}
```

Material 3 is the default. Access colors via `MaterialTheme.colorScheme` and text styles via `MaterialTheme.typography`.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native (Paper) | Jetpack Compose Material 3 |
|---|---|---|
| Theme provider | `<PaperProvider theme={...}>` | `MaterialTheme { }` wrapper |
| Primary color | `theme.colors.primary` | `MaterialTheme.colorScheme.primary` |
| Button | `<Button mode="contained">` | `Button { Text(...) }` |
| Card | `<Card>` | `Card { }` |
| Typography | `<Title>`, `<Paragraph>` | `MaterialTheme.typography.titleLarge` etc. |
| App bar | `<Appbar.Header>` | `TopAppBar` / `CenterAlignedTopAppBar` |
| Built-in by default | No (third-party) | Yes (project template) |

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
import androidx.compose.material3.Button
import androidx.compose.material3.Card
import androidx.compose.material3.CardDefaults
import androidx.compose.material3.ExperimentalMaterial3Api
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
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
                Material3BasicsDemo()
            }
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun Material3BasicsDemo() {
    val context = LocalContext.current

    Scaffold(
        modifier = Modifier.fillMaxSize(),
        topBar = {
            TopAppBar(
                title = { Text("Material 3 Basics") },
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = MaterialTheme.colorScheme.primaryContainer,
                    titleContentColor = MaterialTheme.colorScheme.onPrimaryContainer
                )
            )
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
                text = "Material 3 is built into Compose — like RN Paper, but default.",
                style = MaterialTheme.typography.bodyLarge
            )
            Card(
                modifier = Modifier.fillMaxWidth(),
                colors = CardDefaults.cardColors(
                    containerColor = MaterialTheme.colorScheme.surfaceVariant
                ),
                elevation = CardDefaults.cardElevation(defaultElevation = 4.dp)
            ) {
                Column(
                    modifier = Modifier.padding(16.dp),
                    verticalArrangement = Arrangement.spacedBy(8.dp)
                ) {
                    Text(
                        text = "Welcome Card",
                        style = MaterialTheme.typography.titleLarge
                    )
                    Text(
                        text = "Colors come from MaterialTheme.colorScheme. " +
                            "Typography from MaterialTheme.typography.",
                        style = MaterialTheme.typography.bodyMedium
                    )
                    Button(
                        onClick = {
                            Toast.makeText(context, "Material 3 button tapped!", Toast.LENGTH_SHORT).show()
                        }
                    ) {
                        Text("Get Started")
                    }
                }
            }
            Text(
                text = "Primary: ${MaterialTheme.colorScheme.primary}",
                style = MaterialTheme.typography.labelSmall,
                color = MaterialTheme.colorScheme.primary
            )
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Preview(showBackground = true)
@Composable
private fun Material3BasicsDemoPreview() {
    RNComposeWorkbookTheme {
        Material3BasicsDemo()
    }
}
```

## 8. How to Run

1. Replace `MainActivity.kt` with the code above.
2. Fix package and theme import.
3. Run on emulator or device.

## 9. Expected Output

A screen with a colored top app bar titled "Material 3 Basics", descriptive text, an elevated card with title/body/button, and a small label showing the primary color. Tapping **Get Started** shows a Toast.

## 10. Practice Task

Add an `OutlinedButton` and a `TextButton` below the existing `Button`. Use different Material 3 color roles (`secondary`, `tertiary`) for each button's content.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified code here.
```

### What I Changed

- 

## 12. Screenshot Proof

Screenshot showing the top app bar, card, and at least one Material 3 button.

Suggested filename: `03-05-material3-basics.png`

## 13. Common Mistakes

- **Using Material 2 imports:** Ensure imports are from `androidx.compose.material3`, not `material`.
- **Forgetting `@OptIn(ExperimentalMaterial3Api::class)`:** Required for some Material 3 APIs like `TopAppBar`.
- **Hardcoding colors:** Prefer `MaterialTheme.colorScheme.*` so dark mode works automatically.
- **Not wrapping in theme:** Composables outside `MaterialTheme { }` won't have design tokens.

## 14. Summary

Material 3 is Compose's built-in design system. Use `MaterialTheme.colorScheme` for colors and `MaterialTheme.typography` for text styles. Components like `Button`, `Card`, and `TopAppBar` give you polished UI without a third-party library—similar to React Native Paper but included by default.
