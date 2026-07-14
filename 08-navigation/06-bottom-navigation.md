# Bottom Navigation

## 1. Goal

Build a tabbed app with Material 3 `NavigationBar` and multiple top-level routes—mapping React Navigation bottom tabs to Compose.

## 2. Why This Matters for React Native Developers

Most consumer apps use bottom tabs for primary sections. RN's `createBottomTabNavigator` maps to a `Scaffold` with `NavigationBar` plus a `NavHost` that switches between tab routes without stacking tabs on each other incorrectly.

## 3. React Native Mental Model

```tsx
const Tab = createBottomTabNavigator();

<Tab.Navigator>
  <Tab.Screen name="Home" component={HomeScreen} />
  <Tab.Screen name="Search" component={SearchScreen} />
  <Tab.Screen name="Profile" component={ProfileScreen} />
</Tab.Navigator>
```

Each tab maintains its own stack in full tab navigators.

## 4. Jetpack Compose Mental Model

```kotlin
Scaffold(
    bottomBar = {
        NavigationBar {
            tabs.forEach { tab ->
                NavigationBarItem(
                    selected = currentRoute == tab.route,
                    onClick = { navController.navigate(tab.route) { launchSingleTop = true; restoreState = true } },
                    icon = { Icon(tab.icon) },
                    label = { Text(tab.label) }
                )
            }
        }
    }
) { NavHost(...) }
```

Use `launchSingleTop` and `restoreState` for proper tab behavior.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Navigation | Navigation Compose |
|---|---|---|
| Tab bar | Bottom tab navigator | `NavigationBar` |
| Tab item | `Tab.Screen` | `NavigationBarItem` |
| Icons | `tabBarIcon` option | `icon` composable slot |
| Selected state | Automatic | Compare `currentRoute` |
| Reselect tab | Pop to top (configurable) | `popUpTo` start destination |
| Per-tab stack | Nested stack navigator | Nested NavHost per tab (advanced) |
| Hide tab bar | `tabBarStyle: { display: 'none' }` | Conditional `bottomBar` in Scaffold |

## 6. Code Practice Setup

- **File:** Replace `MainActivity.kt`.
- **Package:** `com.example.rncomposeworkbook`.
- **Gradle dependency:**

  ```kotlin
  implementation("androidx.navigation:navigation-compose:2.8.4")
  ```

- **Action:** Sync Gradle, paste Section 7, **Run**.

## 7. Copy-Paste Working Code

**File: `MainActivity.kt`** — complete bottom nav with Home, Search, Profile tabs.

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
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Home
import androidx.compose.material.icons.filled.Person
import androidx.compose.material.icons.filled.Search
import androidx.compose.material3.Icon
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.NavigationBar
import androidx.compose.material3.NavigationBarItem
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.vector.ImageVector
import androidx.compose.ui.unit.dp
import androidx.navigation.NavGraph.Companion.findStartDestination
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.compose.currentBackStackEntryAsState
import androidx.navigation.compose.rememberNavController
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme

object TabRoutes {
    const val HOME = "tab_home"
    const val SEARCH = "tab_search"
    const val PROFILE = "tab_profile"
}

data class TabItem(val route: String, val label: String, val icon: ImageVector)

private val tabItems = listOf(
    TabItem(TabRoutes.HOME, "Home", Icons.Default.Home),
    TabItem(TabRoutes.SEARCH, "Search", Icons.Default.Search),
    TabItem(TabRoutes.PROFILE, "Profile", Icons.Default.Person)
)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                BottomNavDemoApp()
            }
        }
    }
}

@Composable
fun BottomNavDemoApp() {
    val navController = rememberNavController()
    val navBackStackEntry by navController.currentBackStackEntryAsState()
    val currentRoute = navBackStackEntry?.destination?.route

    Scaffold(
        modifier = Modifier.fillMaxSize(),
        bottomBar = {
            NavigationBar {
                tabItems.forEach { tab ->
                    NavigationBarItem(
                        selected = currentRoute == tab.route,
                        onClick = {
                            navController.navigate(tab.route) {
                                popUpTo(navController.graph.findStartDestination().id) {
                                    saveState = true
                                }
                                launchSingleTop = true
                                restoreState = true
                            }
                        },
                        icon = { Icon(tab.icon, contentDescription = tab.label) },
                        label = { Text(tab.label) }
                    )
                }
            }
        }
    ) { innerPadding ->
        NavHost(
            navController = navController,
            startDestination = TabRoutes.HOME,
            modifier = Modifier.padding(innerPadding)
        ) {
            composable(TabRoutes.HOME) {
                TabScreenContent("Home", "🏠 Main feed tab")
            }
            composable(TabRoutes.SEARCH) {
                TabScreenContent("Search", "🔍 Find content tab")
            }
            composable(TabRoutes.PROFILE) {
                TabScreenContent("Profile", "👤 Account tab")
            }
        }
    }
}

@Composable
fun TabScreenContent(title: String, subtitle: String) {
    Column(
        modifier = Modifier.fillMaxSize().padding(24.dp),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(title, style = MaterialTheme.typography.headlineMedium)
        Text(subtitle, style = MaterialTheme.typography.bodyLarge)
    }
}
```

## 8. How to Run

1. Paste code, run app.
2. Tap each bottom tab—content and selection indicator update.
3. Switch tabs repeatedly—state restores without duplicate destinations.

## 9. Expected Output

Three-tab bottom navigation bar. Each tab shows distinct center content. Selected tab is highlighted in the navigation bar.

## 10. Practice Task

Add a badge dot on Search tab icon. Hide bottom bar when navigating to a hypothetical full-screen detail route (comment placeholder). Give each tab its own nested NavHost for stack-within-tab pattern.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Capture app on Search tab with bottom bar visible and Search selected.

Suggested filename: `08-06-bottom-navigation.png`

## 13. Common Mistakes

- **Missing launchSingleTop:** Retaps create duplicate destinations on back stack.
- **Not using restoreState/saveState:** Tab scroll state lost on switch.
- **Separate NavControllers per tab without nesting:** Use one NavHost for simple tabs; nested graphs for stacks per tab.
- **Showing bottom bar on auth screens:** Conditionally omit `bottomBar` in Scaffold.

## 14. Summary

Bottom navigation in Compose pairs `NavigationBar` with a single `NavHost` for simple tab apps—like RN bottom tabs. Use proper `navigate { popUpTo; launchSingleTop; restoreState }` options for native tab behavior. Nested NavHosts come when each tab needs its own stack.
