# Screen Routes

## 1. Goal

Define and organize screen routes as constants—the Compose equivalent of centralizing React Navigation screen names and avoiding magic strings.

## 2. Why This Matters for React Native Developers

Scattered route strings `"Detial"` vs `"Detail"` cause bugs. RN apps use constants or typed navigators; Compose uses a `object Routes` or sealed class with route strings referenced in both `NavHost` and `navigate()` calls.

## 3. React Native Mental Model

```tsx
export const Routes = {
  Home: "Home",
  Profile: "Profile",
  Settings: "Settings",
} as const;

<Stack.Screen name={Routes.Home} component={HomeScreen} />
navigation.navigate(Routes.Profile);
```

## 4. Jetpack Compose Mental Model

```kotlin
object AppRoutes {
    const val HOME = "home"
    const val PROFILE = "profile"
    const val SETTINGS = "settings"
}

NavHost(startDestination = AppRoutes.HOME) {
    composable(AppRoutes.HOME) { ... }
    composable(AppRoutes.PROFILE) { ... }
}
```

For type safety, upgrade later to Kotlin Serialization `@Serializable` routes.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Navigation | Navigation Compose |
|---|---|---|
| Route constants | JS object / enum | Kotlin `object` / sealed class |
| Nested route paths | `"Home/Feed"` | `"home/feed"` or nested NavHost |
| Route params in path | `"User/:id"` | `"user/{userId}"` |
| Type-safe routes | React Navigation v6 typed | `@Serializable` + type-safe APIs |
| Deep links | Linking config | `navDeepLink { }` |
| Refactor safety | TS const enums | Kotlin constants / sealed routes |

## 6. Code Practice Setup

- **File:** Replace `MainActivity.kt` (routes defined at top of same file for single-file paste).
- **Package:** `com.example.rncomposeworkbook`.
- **Gradle dependency:**

  ```kotlin
  implementation("androidx.navigation:navigation-compose:2.8.4")
  ```

- **Action:** Sync Gradle, paste Section 7, **Run**.

## 7. Copy-Paste Working Code

**File: `MainActivity.kt`** — routes object + three-route NavHost.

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
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.compose.rememberNavController
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme

object AppRoutes {
    const val HOME = "home"
    const val PROFILE = "profile"
    const val SETTINGS = "settings"
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                ScreenRoutesDemoApp()
            }
        }
    }
}

@Composable
fun ScreenRoutesDemoApp() {
    val navController = rememberNavController()

    Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
        NavHost(
            navController = navController,
            startDestination = AppRoutes.HOME,
            modifier = Modifier.padding(innerPadding)
        ) {
            composable(AppRoutes.HOME) {
                RoutesHomeScreen(
                    onProfile = { navController.navigate(AppRoutes.PROFILE) },
                    onSettings = { navController.navigate(AppRoutes.SETTINGS) }
                )
            }
            composable(AppRoutes.PROFILE) {
                RoutesSimpleScreen(
                    title = "Profile",
                    route = AppRoutes.PROFILE,
                    onBack = { navController.popBackStack() }
                )
            }
            composable(AppRoutes.SETTINGS) {
                RoutesSimpleScreen(
                    title = "Settings",
                    route = AppRoutes.SETTINGS,
                    onBack = { navController.popBackStack() }
                )
            }
        }
    }
}

@Composable
fun RoutesHomeScreen(onProfile: () -> Unit, onSettings: () -> Unit) {
    Column(
        modifier = Modifier.fillMaxSize().padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp, Alignment.CenterVertically),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text("Screen Routes", style = MaterialTheme.typography.headlineMedium)
        Text("Routes live in AppRoutes object", style = MaterialTheme.typography.bodyLarge)
        Button(onClick = onProfile, modifier = Modifier.fillMaxWidth()) {
            Text("→ ${AppRoutes.PROFILE}")
        }
        Button(onClick = onSettings, modifier = Modifier.fillMaxWidth()) {
            Text("→ ${AppRoutes.SETTINGS}")
        }
    }
}

@Composable
fun RoutesSimpleScreen(title: String, route: String, onBack: () -> Unit) {
    Column(
        modifier = Modifier.fillMaxSize().padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp, Alignment.CenterVertically),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(title, style = MaterialTheme.typography.headlineMedium)
        Text("Current route: $route", style = MaterialTheme.typography.bodyLarge)
        Button(onClick = onBack) { Text("Back") }
    }
}
```

## 8. How to Run

1. Paste code into `MainActivity.kt`.
2. Run, navigate to Profile and Settings from Home.
3. Confirm route constants match displayed route strings.

## 9. Expected Output

Home with two navigation buttons labeled with route constants. Profile and Settings screens show their route name. Back returns to Home.

## 10. Practice Task

Convert `AppRoutes` to a sealed class with `val route: String`. Add nested route constant `PROFILE_EDIT = "profile/edit"` as comment for future nested graph lesson.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Show Home screen with route-labeled buttons.

Suggested filename: `08-04-screen-routes.png`

## 13. Common Mistakes

- **Typos in route strings:** `"profle"` navigates nowhere—use constants everywhere.
- **Different strings in composable vs navigate:** Single source of truth in `AppRoutes`.
- **Uppercase routes:** Compose convention is lowercase/snake_case paths— unlike RN PascalCase screen names.
- **Routes file not shared:** When splitting files, put `AppRoutes` in `navigation/Routes.kt` in real projects.

## 14. Summary

Centralize routes in a Kotlin `object` or sealed class—same discipline as RN route constants. Reference `AppRoutes.X` in both `NavHost` and `navigate()` to prevent typos and simplify refactors. Upgrade to type-safe routes when the app grows.
