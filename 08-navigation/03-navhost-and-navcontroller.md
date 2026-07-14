# NavHost and NavController

## 1. Goal

Understand `NavHost` as the composition boundary for navigation and `NavController` as the imperative API for moving through the back stack.

## 2. Why This Matters for React Native Developers

`NavigationContainer` + stack navigator in RN defines where screens live. In Compose, `NavHost` registers routes and `NavController` drives transitions—same split between declarative graph and imperative navigation calls.

## 3. React Native Mental Model

```tsx
const navigation = useNavigation();

navigation.navigate("Settings");
navigation.replace("Login");
navigation.reset({ index: 0, routes: [{ name: "Home" }] });
```

The navigator holds the stack; screens call methods on `navigation`.

## 4. Jetpack Compose Mental Model

```kotlin
val navController = rememberNavController()

navController.navigate("settings")
navController.popBackStack()
navController.navigate("login") { popUpTo("home") { inclusive = true } }
```

Create controller with `rememberNavController()` at the NavHost level; pass nav actions down as lambdas.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Navigation | Navigation Compose |
|---|---|---|
| Graph definition | Stack.Screen declarations | `NavHost { composable() }` |
| Controller access | `useNavigation()` hook | `NavController` parameter or remember |
| Navigate forward | `navigate()` | `navController.navigate()` |
| Pop one screen | `goBack()` | `popBackStack()` |
| Pop to root | `popToTop()` | `popBackStack("home", false)` |
| Replace stack | `reset()` | `navigate() { popUpTo ... }` |
| Observe route | `useRoute()` | `currentBackStackEntryAsState()` |

## 6. Code Practice Setup

- **File:** Replace `MainActivity.kt`.
- **Package:** `com.example.rncomposeworkbook`.
- **Gradle dependency:**

  ```kotlin
  // app/build.gradle.kts
  implementation("androidx.navigation:navigation-compose:2.8.4")
  ```

- **Action:** Sync Gradle, paste Section 7, **Run**.

## 7. Copy-Paste Working Code

**File: `MainActivity.kt`** — three-screen stack demonstrating NavController operations.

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

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                NavHostControllerDemoApp()
            }
        }
    }
}

@Composable
fun NavHostControllerDemoApp() {
    val navController = rememberNavController()
    val backStackEntry by navController.currentBackStackEntryAsState()
    val currentRoute = backStackEntry?.destination?.route ?: "?"

    Scaffold(
        modifier = Modifier.fillMaxSize(),
        topBar = {
            Text(
                text = "Route: $currentRoute",
                style = MaterialTheme.typography.titleMedium,
                modifier = Modifier.padding(16.dp)
            )
        }
    ) { innerPadding ->
        NavHost(
            navController = navController,
            startDestination = "screen_a",
            modifier = Modifier.padding(innerPadding)
        ) {
            composable("screen_a") {
                ScreenA(
                    onNext = { navController.navigate("screen_b") }
                )
            }
            composable("screen_b") {
                ScreenB(
                    onNext = { navController.navigate("screen_c") },
                    onBack = { navController.popBackStack() }
                )
            }
            composable("screen_c") {
                ScreenC(
                    onPopToA = {
                        navController.popBackStack("screen_a", inclusive = false)
                    },
                    onBack = { navController.popBackStack() }
                )
            }
        }
    }
}

@Composable
private fun ScreenA(onNext: () -> Unit) {
    NavDemoScreen(title = "Screen A (start)", subtitle = "NavController.navigate() pushes B") {
        Button(onClick = onNext, modifier = Modifier.fillMaxWidth()) { Text("Navigate to B") }
    }
}

@Composable
private fun ScreenB(onNext: () -> Unit, onBack: () -> Unit) {
    NavDemoScreen(title = "Screen B", subtitle = "popBackStack() pops one level") {
        Button(onClick = onNext, modifier = Modifier.fillMaxWidth()) { Text("Navigate to C") }
        Button(onClick = onBack, modifier = Modifier.fillMaxWidth()) { Text("Pop back to A") }
    }
}

@Composable
private fun ScreenC(onPopToA: () -> Unit, onBack: () -> Unit) {
    NavDemoScreen(title = "Screen C", subtitle = "popBackStack(route) pops to A") {
        Button(onClick = onPopToA, modifier = Modifier.fillMaxWidth()) { Text("Pop to A (keep A)") }
        Button(onClick = onBack, modifier = Modifier.fillMaxWidth()) { Text("Pop once (to B)") }
    }
}

@Composable
private fun NavDemoScreen(
    title: String,
    subtitle: String,
    actions: @Composable () -> Unit
) {
    Column(
        modifier = Modifier.fillMaxSize().padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp, Alignment.CenterVertically),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(title, style = MaterialTheme.typography.headlineMedium)
        Text(subtitle, style = MaterialTheme.typography.bodyLarge)
        actions()
    }
}
```

## 8. How to Run

1. Ensure navigation-compose dependency is synced.
2. Paste code, run app.
3. Navigate A → B → C, try both pop buttons.
4. Watch top bar route label update.

## 9. Expected Output

Top bar shows current route (`screen_a`, `screen_b`, `screen_c`). Buttons demonstrate forward navigation, single pop, and pop-to-route.

## 10. Practice Task

Add `popUpTo` with `inclusive = true` to clear entire stack on a "Logout" button. Log back stack size using `navController.backQueue` in debug (read-only inspection).

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Capture Screen C with route label visible and buttons showing.

Suggested filename: `08-03-navhost-navcontroller.png`

## 13. Common Mistakes

- **Creating NavController inside each screen:** Hoist to app/root composable.
- **NavHost without startDestination:** Required parameter—compile error if missing.
- **popBackStack to unknown route:** Returns false—handle empty stack.
- **Passing NavController to every composable:** Prefer lambda callbacks for cleaner architecture.

## 14. Summary

`NavHost` declares your route graph; `NavController` executes navigation actions. `rememberNavController()` lives alongside `NavHost`; observe `currentBackStackEntryAsState()` for toolbar titles. This is the Compose equivalent of React Navigation's container + `useNavigation()`.
