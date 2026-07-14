# Compose Navigation vs React Navigation

## 1. Goal

Compare navigation mental models between React Navigation and Jetpack Navigation Compose before writing your first `NavHost`.

## 2. Why This Matters for React Native Developers

You already think in stacks, routes, and `navigation.navigate()`. Navigation Compose uses the same concepts—routes as strings, a back stack, and nested graphs—but the setup lives in Kotlin composables instead of JS navigator configs.

## 3. React Native Mental Model

```tsx
const Stack = createNativeStackNavigator();

<NavigationContainer>
  <Stack.Navigator>
    <Stack.Screen name="Home" component={HomeScreen} />
    <Stack.Screen name="Detail" component={DetailScreen} />
  </Stack.Navigator>
</NavigationContainer>

// In screen:
navigation.navigate("Detail", { id: 42 });
```

## 4. Jetpack Compose Mental Model

```kotlin
val navController = rememberNavController()

NavHost(navController = navController, startDestination = "home") {
    composable("home") { HomeScreen(onNavigateDetail = { navController.navigate("detail") }) }
    composable("detail") { DetailScreen(onBack = { navController.popBackStack() }) }
}
```

`NavController` ≈ `navigation` prop; `NavHost` ≈ `NavigationContainer` + navigator.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Navigation | Navigation Compose |
|---|---|---|
| Container | `NavigationContainer` | `NavHost` |
| Controller | `navigation` prop | `NavController` |
| Route name | Screen `name` | Route string in `composable()` |
| Navigate | `navigation.navigate("Detail", params)` | `navController.navigate("detail")` |
| Go back | `navigation.goBack()` | `navController.popBackStack()` |
| Start screen | `initialRouteName` | `startDestination` |
| Params | Route params object | Route arguments / query strings |
| Tabs | Bottom tabs navigator | `NavigationBar` + nested NavHost |
| Type-safe routes | Typed navigator (v6+) | Kotlin sealed routes / `@Serializable` |

## 6. Code Practice Setup

- **File:** Replace `MainActivity.kt` in your local Compose project.
- **Package:** `com.example.rncomposeworkbook`.
- **Gradle dependency (required for all navigation lessons):**

  In `gradle/libs.versions.toml` (version catalog):
  ```toml
  [versions]
  navigationCompose = "2.8.4"

  [libraries]
  androidx-navigation-compose = { group = "androidx.navigation", name = "navigation-compose", version.ref = "navigationCompose" }
  ```

  In `app/build.gradle.kts`:
  ```kotlin
  dependencies {
      implementation(libs.androidx.navigation.compose)
  }
  ```

  Or without catalog, in `app/build.gradle.kts`:
  ```kotlin
  dependencies {
      implementation("androidx.navigation:navigation-compose:2.8.4")
  }
  ```

- **Action:** Sync Gradle, paste Section 7 code into `MainActivity.kt`, fix package/theme, then **Run**.

## 7. Copy-Paste Working Code

**File: `MainActivity.kt`** — complete single-file NavHost demo comparing Home and Detail screens.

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
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.compose.rememberNavController
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                NavigationOverviewApp()
            }
        }
    }
}

@Composable
fun NavigationOverviewApp() {
    val navController = rememberNavController()

    Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
        NavHost(
            navController = navController,
            startDestination = "home",
            modifier = Modifier.padding(innerPadding)
        ) {
            composable("home") {
                HomeOverviewScreen(
                    onGoDetail = { navController.navigate("detail") }
                )
            }
            composable("detail") {
                DetailOverviewScreen(
                    onBack = { navController.popBackStack() }
                )
            }
        }
    }
}

@Composable
fun HomeOverviewScreen(onGoDetail: () -> Unit) {
    Column(
        modifier = Modifier.fillMaxSize().padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp, Alignment.CenterVertically),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text("Home Screen", style = MaterialTheme.typography.headlineMedium)
        Text("NavHost ≈ NavigationContainer", style = MaterialTheme.typography.bodyLarge)
        Button(onClick = onGoDetail) {
            Text("Go to Detail")
        }
    }
}

@Composable
fun DetailOverviewScreen(onBack: () -> Unit) {
    Column(
        modifier = Modifier.fillMaxSize().padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp, Alignment.CenterVertically),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text("Detail Screen", style = MaterialTheme.typography.headlineMedium)
        Text("popBackStack() ≈ goBack()", style = MaterialTheme.typography.bodyLarge)
        Button(onClick = onBack) {
            Text("Go back")
        }
    }
}

@Preview(showBackground = true)
@Composable
private fun HomeOverviewPreview() {
    RNComposeWorkbookTheme {
        HomeOverviewScreen(onGoDetail = {})
    }
}
```

## 8. How to Run

1. Add navigation-compose dependency and sync Gradle.
2. Replace `MainActivity.kt` with the code above.
3. Run, tap **Go to Detail**, then **Go back** (or system back).

## 9. Expected Output

Home screen with navigate button. Detail screen after tap. Back returns to Home. System back button also pops the stack.

## 10. Practice Task

Add a third route `"about"` reachable from Home. Show current route name in each screen header. Read Navigation Compose docs on `navController.currentBackStackEntryAsState()`.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Capture Home screen and Detail screen as separate screenshots.

Suggested filenames: `08-01-nav-home.png`, `08-01-nav-detail.png`

## 13. Common Mistakes

- **Skipping Gradle dependency:** NavHost imports fail without `navigation-compose`.
- **Multiple NavControllers:** One app scaffold should share one controller per graph.
- **Hard navigation in child without callback:** Pass lambdas from NavHost scope for testability.
- **Expecting automatic deep linking:** Must configure separately— not default.

## 14. Summary

Navigation Compose maps cleanly from React Navigation: `NavHost` is your container, `NavController` is your `navigation` object, route strings replace screen names, and `popBackStack()` is `goBack()`. Add the Gradle dependency once, then every navigation lesson builds on this foundation.
