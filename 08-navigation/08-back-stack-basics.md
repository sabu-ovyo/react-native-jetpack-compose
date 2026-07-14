# Back Stack Basics

## 1. Goal

Master the back stack: push, pop, popUpTo, and system back behavior—the Compose equivalent of understanding React Navigation stack history.

## 2. Why This Matters for React Native Developers

Misunderstanding the stack causes "can't go back", duplicate screens, or logout flows that leave auth screens reachable. RN's `goBack`, `popToTop`, and `reset` map to `popBackStack`, `popUpTo`, and navigate with options in Compose.

## 3. React Native Mental Model

```tsx
navigation.navigate("B");  // push
navigation.goBack();       // pop
navigation.popToTop();     // pop to first screen
navigation.reset({
  index: 0,
  routes: [{ name: "Login" }],
});
```

## 4. Jetpack Compose Mental Model

```kotlin
navController.navigate("b")                    // push
navController.popBackStack()                   // pop one
navController.popBackStack("a", inclusive = false)  // pop to a, keep a
navController.navigate("login") {
    popUpTo("home") { inclusive = true }     // clear through home
    launchSingleTop = true
}
```

System back button calls `popBackStack()` automatically when NavHost handles it.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Navigation | Navigation Compose |
|---|---|---|
| Push | `navigate()` | `navigate()` |
| Pop one | `goBack()` | `popBackStack()` |
| Pop to named | `popToTop()` / loop goBack | `popBackStack(route, inclusive)` |
| Clear stack on navigate | `reset()` | `navigate { popUpTo { inclusive } }` |
| Hardware back (Android) | BackHandler | Automatic via NavHost + predictive back |
| Can go back? | `navigation.canGoBack()` | `navController.previousBackStackEntry != null` |
| Stack inspection | DevTools | `backQueue` in debugger |

## 6. Code Practice Setup

- **File:** Replace `MainActivity.kt`.
- **Package:** `com.example.rncomposeworkbook`.
- **Gradle dependency:**

  ```kotlin
  implementation("androidx.navigation:navigation-compose:2.8.4")
  ```

- **Action:** Sync Gradle, paste Section 7, **Run**.

## 7. Copy-Paste Working Code

**File: `MainActivity.kt`** — linear stack A→B→C with pop demos and stack size display.

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Button
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.compose.currentBackStackEntryAsState
import androidx.navigation.compose.rememberNavController
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme

object StackRoutes {
    const val A = "stack_a"
    const val B = "stack_b"
    const val C = "stack_c"
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                BackStackDemoApp()
            }
        }
    }
}

@Composable
fun BackStackDemoApp() {
    val navController = rememberNavController()
    val entry by navController.currentBackStackEntryAsState()
    val canGoBack = navController.previousBackStackEntry != null

    Scaffold(
        topBar = {
            Column(modifier = Modifier.padding(16.dp)) {
                Text("Back Stack Basics", style = MaterialTheme.typography.titleMedium)
                Text("Current: ${entry?.destination?.route ?: "?"}", style = MaterialTheme.typography.bodySmall)
                Text("Can go back: $canGoBack", style = MaterialTheme.typography.bodySmall)
            }
        }
    ) { innerPadding ->
        NavHost(
            navController = navController,
            startDestination = StackRoutes.A,
            modifier = Modifier.padding(innerPadding)
        ) {
            composable(StackRoutes.A) {
                StackScreen(
                    name = "A (root)",
                    onPushB = { navController.navigate(StackRoutes.B) }
                )
            }
            composable(StackRoutes.B) {
                StackScreen(
                    name = "B",
                    onPushB = { navController.navigate(StackRoutes.C) },
                    onPop = { navController.popBackStack() },
                    onPopToA = { navController.popBackStack(StackRoutes.A, inclusive = false) }
                )
            }
            composable(StackRoutes.C) {
                StackScreen(
                    name = "C (top)",
                    onPop = { navController.popBackStack() },
                    onPopToA = {
                        navController.popBackStack(StackRoutes.A, inclusive = false)
                    },
                    onResetToA = {
                        navController.navigate(StackRoutes.A) {
                            popUpTo(StackRoutes.A) { inclusive = true }
                            launchSingleTop = true
                        }
                    }
                )
            }
        }
    }
}

@Composable
fun StackScreen(
    name: String,
    onPushB: (() -> Unit)? = null,
    onPop: (() -> Unit)? = null,
    onPopToA: (() -> Unit)? = null,
    onResetToA: (() -> Unit)? = null
) {
    Column(
        modifier = Modifier.fillMaxSize().padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(8.dp, Alignment.CenterVertically),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(name, style = MaterialTheme.typography.headlineMedium)
        onPushB?.let { action ->
            Button(onClick = action, modifier = Modifier.fillMaxWidth()) { Text("Push next") }
        }
        onPop?.let { action ->
            Button(onClick = action, modifier = Modifier.fillMaxWidth()) { Text("Pop once") }
        }
        onPopToA?.let { action ->
            Button(onClick = action, modifier = Modifier.fillMaxWidth()) { Text("Pop to A") }
        }
        onResetToA?.let { action ->
            Button(onClick = action, modifier = Modifier.fillMaxWidth()) { Text("Reset stack to A") }
        }
    }
}
```

## 8. How to Run

1. Paste code, run.
2. Push A → B → C using buttons.
3. Try Pop once, Pop to A, Reset stack.
4. Use emulator system back button and compare.

## 9. Expected Output

Header shows current route and whether back is possible. Stack operations match button labels. System back pops one level at a time.

## 10. Practice Task

Implement fake logout from C: navigate to A with `popUpTo(0)` pattern clearing entire graph. Log `canGoBack` before each action in Logcat mentally.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Show screen C with "Can go back: true" in header.

Suggested filename: `08-08-back-stack-basics.png`

## 13. Common Mistakes

- **inclusive = true vs false confusion:** `true` removes the named destination too; `false` keeps it.
- **popUpTo wrong route:** Nothing happens or unexpected clear—verify route exists in graph.
- **Ignoring system back:** NavHost handles it—don't duplicate unless intercepting with `BackHandler`.
- **Navigate instead of pop for back UX:** Users expect back to pop, not push duplicate.

## 14. Summary

The back stack is the same linked history as React Navigation stacks. `popBackStack` pops, `popUpTo` clears on navigate, and `inclusive` controls whether the target route stays. Test with buttons and system back until behavior feels automatic.
