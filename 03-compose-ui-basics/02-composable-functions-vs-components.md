# Composable Functions vs Components

## 1. Goal

Learn that `@Composable` functions are Compose's equivalent of React components: reusable UI units that can accept parameters and compose other UI building blocks.

## 2. Why This Matters for React Native Developers

You already split screens into `<Header />`, `<Card />`, and `<Footer />`. Compose uses the same decomposition pattern, but as Kotlin functions instead of JSX tags. Mastering this early makes every later topic easier.

## 3. React Native Mental Model

Components are functions (or classes) that return JSX. You nest them like HTML tags.

```tsx
function Greeting({ name }: { name: string }) {
  return <Text>Hello, {name}!</Text>;
}

function App() {
  return (
    <View>
      <Greeting name="Alex" />
      <Greeting name="Sam" />
    </View>
  );
}
```

Parameters act like props. Composition happens by nesting components inside other components.

## 4. Jetpack Compose Mental Model

Composable functions are annotated with `@Composable` and called from other composables—never from regular Kotlin code.

```kotlin
@Composable
fun Greeting(name: String) {
    Text("Hello, $name!")
}

@Composable
fun AppScreen() {
    Column {
        Greeting("Alex")
        Greeting("Sam")
    }
}
```

There is no `return` of a UI tree object. The function **describes** UI by calling other composables during execution.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Unit of reuse | Component | `@Composable` function |
| Parameters | Props object / destructuring | Function parameters |
| Nesting | JSX children | Calling composables inside composables |
| Annotation | None (function name PascalCase) | `@Composable` required |
| Can call from anywhere | Yes (within React tree) | Only from composables or `setContent` |
| Preview | Storybook / Expo | `@Preview` annotation |

## 6. Code Practice Setup

- **File:** Replace the entire contents of `MainActivity.kt`.
- **Package:** `com.example.rncomposeworkbook` (replace with yours).
- **Action:** Paste Section 7 code, fix package/theme imports, click **Run**.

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
import androidx.compose.foundation.layout.padding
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
                    ComposableVsComponentDemo(
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@Composable
fun GreetingCard(name: String, role: String) {
    Column(
        modifier = Modifier.padding(12.dp),
        verticalArrangement = Arrangement.spacedBy(4.dp)
    ) {
        Text(
            text = "Hello, $name!",
            style = MaterialTheme.typography.titleMedium
        )
        Text(
            text = role,
            style = MaterialTheme.typography.bodyMedium,
            color = MaterialTheme.colorScheme.onSurfaceVariant
        )
    }
}

@Composable
fun ComposableVsComponentDemo(modifier: Modifier = Modifier) {
    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp)
    ) {
        Text(
            text = "Composable Functions vs Components",
            style = MaterialTheme.typography.headlineSmall
        )
        Text(
            text = "Each card below is a reusable @Composable — like a RN component.",
            style = MaterialTheme.typography.bodyMedium
        )
        GreetingCard(name = "Alex", role = "React Native Developer")
        GreetingCard(name = "Sam", role = "Learning Compose")
        GreetingCard(name = "Jordan", role = "Android Developer")
    }
}

@Preview(showBackground = true)
@Composable
private fun ComposableVsComponentDemoPreview() {
    RNComposeWorkbookTheme {
        ComposableVsComponentDemo()
    }
}
```

## 8. How to Run

1. Replace `MainActivity.kt` with the code above.
2. Fix the package and theme import.
3. Run on an emulator or device.

## 9. Expected Output

A screen with a title, explanatory text, and three greeting cards stacked vertically. Each card shows a name and role on separate lines.

## 10. Practice Task

Extract `GreetingCard` into a version that accepts an optional `emoji` parameter defaulting to `"👋"`. Display the emoji before the name. Add a fourth card with a custom emoji.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified code here.
```

### What I Changed

- 

## 12. Screenshot Proof

Screenshot showing at least three greeting cards with your custom emoji change.

Suggested filename: `03-02-composable-functions-vs-components.png`

## 13. Common Mistakes

- **Calling composables from regular functions:** Only composables (and `setContent`) can invoke composables.
- **Using PascalCase inconsistently:** Composable function names should be PascalCase, like React components.
- **Putting business logic inside UI composables:** Keep composables focused on UI; extract logic when it grows.
- **Forgetting `@Composable` annotation:** The compiler will error if you omit it.

## 14. Summary

React components and Compose composables solve the same problem: reusable, parameterized UI units composed together. Components return JSX; composables call other composables during execution. The decomposition mindset you use in React Native transfers directly to Compose.
