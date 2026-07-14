# Compose vs React Native

## 1. Goal

Understand how Jetpack Compose and React Native both treat UI as a function of state, and recognize the key architectural differences before writing your first Compose screen.

## 2. Why This Matters for React Native Developers

If you already think in components, props, and state, Compose will feel familiar—but the runtime, tooling, and platform integration are different. Mapping React Native concepts to Compose early prevents you from fighting the framework later.

## 3. React Native Mental Model

In React Native, you build screens from JavaScript/TypeScript components. The React reconciler updates the native view tree when state changes.

```tsx
import { useState } from "react";
import { View, Text, Button } from "react-native";

export default function CounterScreen() {
  const [count, setCount] = useState(0);

  return (
    <View style={{ padding: 16 }}>
      <Text>Count: {count}</Text>
      <Button title="Increment" onPress={() => setCount(count + 1)} />
    </View>
  );
}
```

Key ideas: declarative UI, one-way data flow, re-render on state change, JSX describes the tree.

## 4. Jetpack Compose Mental Model

Compose uses Kotlin functions annotated with `@Composable`. When state changes, Compose **recomposes** only the affected parts of the UI—not the entire Activity by default.

```kotlin
@Composable
fun CounterScreen() {
    var count by remember { mutableStateOf(0) }

    Column(modifier = Modifier.padding(16.dp)) {
        Text("Count: $count")
        Button(onClick = { count++ }) {
            Text("Increment")
        }
    }
}
```

Key ideas: declarative UI, composable functions instead of components, recomposition instead of re-render, no separate XML layout files.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| UI language | JSX/TSX in JS/TS | Kotlin functions |
| Building block | Component | `@Composable` function |
| State hook | `useState` | `remember` + `mutableStateOf` |
| Update cycle | Re-render + reconciliation | Recomposition |
| Styling | `style` prop / StyleSheet | `Modifier` chain |
| Preview | Fast Refresh / Expo | `@Preview` in Android Studio |
| Platform | iOS + Android (JS bridge) | Android native (Kotlin) |
| Design system | Custom or libraries | Material 3 built-in |

## 6. Code Practice Setup

- **File:** Replace the entire contents of `MainActivity.kt` in your local Compose project.
- **Package:** Use `com.example.rncomposeworkbook` (replace with your own package name if different).
- **Dependencies:** Material 3 should already be included in a standard Empty Compose Activity template.
- **Action:** Delete everything in `MainActivity.kt`, paste the code from Section 7, fix the package line, then click **Run**.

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

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    ComposeVsRnDemo(
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@Composable
fun ComposeVsRnDemo(modifier: Modifier = Modifier) {
    var count by remember { mutableStateOf(0) }

    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp, Alignment.CenterVertically),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(
            text = "Compose vs React Native",
            style = MaterialTheme.typography.headlineSmall
        )
        Text(
            text = "UI is a function of state — just like RN.",
            style = MaterialTheme.typography.bodyLarge
        )
        Text(
            text = "Count: $count",
            style = MaterialTheme.typography.titleLarge
        )
        Button(onClick = { count++ }) {
            Text("Increment")
        }
        Text(
            text = "Tap the button. Only this composable recomposes.",
            style = MaterialTheme.typography.bodySmall
        )
    }
}

@Preview(showBackground = true)
@Composable
private fun ComposeVsRnDemoPreview() {
    RNComposeWorkbookTheme {
        ComposeVsRnDemo()
    }
}
```

## 8. How to Run

1. Open your Compose project in Android Studio.
2. Replace `MainActivity.kt` with the code above.
3. Update the `package` line and theme import to match your project.
4. Select an emulator or connected device.
5. Click the green **Run** button (or press Ctrl+R / Cmd+R).

## 9. Expected Output

A centered screen showing a title, subtitle, counter starting at `0`, and an **Increment** button. Each tap increases the count. The UI updates instantly without navigating away or reloading the Activity.

## 10. Practice Task

Add a **Decrement** button next to Increment. Prevent the count from going below zero. Add a third `Text` that shows `"Even"` or `"Odd"` based on the current count.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Save a screenshot showing the counter at a non-zero value with both buttons visible.

Suggested filename: `03-01-compose-vs-react-native.png`

## 13. Common Mistakes

- **Treating Compose like XML:** You do not inflate layouts; you write functions.
- **Forgetting `remember`:** Without it, state resets on every recomposition.
- **Expecting a JS bridge:** Compose talks directly to Android's rendering system—no Metro bundler.
- **Renaming the theme import:** If your project theme is not `RNComposeWorkbookTheme`, update the import or the app will not compile.

## 14. Summary

React Native and Jetpack Compose both use declarative, state-driven UI. React Native uses components and re-renders through a JS-to-native bridge; Compose uses Kotlin composable functions and recomposes natively on Android. Your RN mental model transfers directly—state changes, UI updates—but the syntax, tooling, and platform layer are different.
