# Spacer vs Margin / Gap

## 1. Goal

Learn three ways to add space between Compose elements—`Spacer`, `Arrangement.spacedBy`, and padding—and understand when each replaces React Native's margin and gap properties.

## 2. Why This Matters for React Native Developers

React Native recently added `gap` to Flexbox. Compose offers `Spacer` (explicit empty space), `Arrangement.spacedBy` (automatic gap between all children), and padding (inside/outside an element). Choosing the right approach keeps layouts clean.

## 3. React Native Mental Model

```tsx
// Gap (modern RN)
<View style={{ flexDirection: "column", gap: 12 }}>
  <Text>Item 1</Text>
  <Text>Item 2</Text>
</View>

// Margin on individual items
<View style={{ marginBottom: 12 }}>
  <Text>Item 1</Text>
</View>

// Spacer equivalent — empty View with flex
<View style={{ height: 12 }} />
```

## 4. Jetpack Compose Mental Model

```kotlin
// spacedBy — like gap
Column(verticalArrangement = Arrangement.spacedBy(12.dp)) {
    Text("Item 1")
    Text("Item 2")
}

// Spacer — explicit empty space
Column {
    Text("Top")
    Spacer(Modifier.height(12.dp))
    Text("Bottom")
}

// Spacer with weight — pushes content apart
Row {
    Text("Left")
    Spacer(Modifier.weight(1f))
    Text("Right")
}
```

## 5. React Native vs Jetpack Compose Comparison

| React Native | Jetpack Compose | Best for |
|---|---|---|
| `gap: 12` | `Arrangement.spacedBy(12.dp)` | Equal spacing between all children |
| `marginBottom: 12` | `Spacer(Modifier.height(12.dp))` or padding | One-off spacing between two items |
| Empty `<View style={{flex: 1}}>` | `Spacer(Modifier.weight(1f))` | Push items to opposite ends |
| `margin: 16` on container | `Modifier.padding(16.dp)` | Outer spacing around group |
| `padding: 8` | `Modifier.padding(8.dp)` | Inner content inset |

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
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.width
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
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
                    SpacerDemo(
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@Composable
fun DemoCard(text: String, modifier: Modifier = Modifier) {
    Text(
        text = text,
        modifier = modifier
            .fillMaxWidth()
            .background(MaterialTheme.colorScheme.primaryContainer)
            .padding(12.dp),
        style = MaterialTheme.typography.bodyLarge
    )
}

@Composable
fun SpacerDemo(modifier: Modifier = Modifier) {
    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(24.dp)
    ) {
        Text("Spacer vs Margin / Gap", style = MaterialTheme.typography.headlineSmall)

        Text("1. Arrangement.spacedBy (like gap):", style = MaterialTheme.typography.titleSmall)
        Column(verticalArrangement = Arrangement.spacedBy(8.dp)) {
            DemoCard("Card A")
            DemoCard("Card B")
            DemoCard("Card C")
        }

        Text("2. Spacer between items:", style = MaterialTheme.typography.titleSmall)
        Column {
            DemoCard("Top card")
            Spacer(Modifier.height(16.dp))
            DemoCard("Bottom card (16dp Spacer above)")
        }

        Text("3. Spacer(weight) to push apart:", style = MaterialTheme.typography.titleSmall)
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .background(MaterialTheme.colorScheme.surfaceVariant)
                .padding(12.dp)
        ) {
            Text("Left", style = MaterialTheme.typography.titleMedium)
            Spacer(Modifier.weight(1f))
            Text("Right", style = MaterialTheme.typography.titleMedium)
        }

        Text("4. Horizontal Spacer in Row:", style = MaterialTheme.typography.titleSmall)
        Row {
            Text("Hello")
            Spacer(Modifier.width(24.dp))
            Text("World")
        }
    }
}

@Preview(showBackground = true)
@Composable
private fun SpacerDemoPreview() {
    RNComposeWorkbookTheme {
        SpacerDemo()
    }
}
```

## 8. How to Run

1. Replace `MainActivity.kt` with the code above.
2. Fix package and theme import.
3. Run on emulator or device.

## 9. Expected Output

Four spacing demos: three cards with equal gap via `spacedBy`, two cards with explicit Spacer between them, a row with Left/Right pushed apart by weighted Spacer, and Hello/World separated by horizontal Spacer.

## 10. Practice Task

Recreate a RN toolbar: `Row` with a title on the left, a weighted Spacer, and two action text labels on the right with `Spacer(Modifier.width(16.dp))` between them.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified code here.
```

### What I Changed

- 

## 12. Screenshot Proof

Screenshot showing all four spacing demos with visible gaps.

Suggested filename: `05-05-spacer-vs-margin-gap.png`

## 13. Common Mistakes

- **Using Spacer when spacedBy works:** Prefer `spacedBy` for uniform gaps—less boilerplate.
- **Spacer with weight outside Row/Column:** Weight requires Row/Column scope.
- **Empty Box instead of Spacer:** `Spacer` is clearer and more semantic.
- **Double spacing:** Both `spacedBy` on parent and Spacer between children adds up.

## 14. Summary

Compose offers three spacing tools: `Arrangement.spacedBy` (like CSS gap), `Spacer` (explicit empty space), and `padding` (inset). Use `Spacer(Modifier.weight(1f))` to push items apart—the equivalent of an empty flex:1 View in React Native.
