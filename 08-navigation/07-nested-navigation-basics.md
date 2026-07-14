# Nested Navigation Basics

## 1. Goal

Understand nested navigation graphs—Compose equivalent of React Navigation nested navigators (e.g. tab stack inside tabs, or auth flow inside root).

## 2. Why This Matters for React Native Developers

Real apps nest navigators: each tab has its own stack, or login flow sits outside main app. RN nests `Stack` inside `Tab`; Compose nests `navigation()` graphs inside a parent `NavHost` or uses separate NavHosts per section.

## 3. React Native Mental Model

```tsx
<Tab.Navigator>
  <Tab.Screen name="Home">
    {() => (
      <Stack.Navigator>
        <Stack.Screen name="Feed" component={FeedScreen} />
        <Stack.Screen name="Post" component={PostScreen} />
      </Stack.Navigator>
    )}
  </Tab.Screen>
</Tab.Navigator>
```

## 4. Jetpack Compose Mental Model

```kotlin
NavHost(navController, startDestination = "main") {
    navigation(startDestination = "feed", route = "home_graph") {
        composable("feed") { FeedScreen(onOpenPost = { navController.navigate("post") }) }
        composable("post") { PostScreen() }
    }
    composable("settings") { SettingsScreen() }
}
```

The `navigation()` builder creates a nested subgraph with its own start destination.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Navigation | Navigation Compose |
|---|---|---|
| Nested navigator | Navigator inside screen | `navigation { }` subgraph |
| Subgraph start | initialRouteName on nested stack | `startDestination` on `navigation()` |
| Route prefix | Implicit screen names | Parent route + child routes |
| Navigate to nested | `"Home/Feed"` or nested API | `"home_graph/feed"` or relative |
| popUpTo subgraph | `popToTop` on nested stack | `popUpTo("home_graph")` |
| Multiple NavHosts | Uncommon | Possible for tabs-with-stacks |

## 6. Code Practice Setup

- **File:** Replace `MainActivity.kt`.
- **Package:** `com.example.rncomposeworkbook`.
- **Gradle dependency:**

  ```kotlin
  implementation("androidx.navigation:navigation-compose:2.8.4")
  ```

- **Action:** Sync Gradle, paste Section 7, **Run**.

## 7. Copy-Paste Working Code

**File: `MainActivity.kt`** — root graph with nested `home_graph` (Feed → Post) and top-level Settings.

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
import androidx.navigation.compose.navigation
import androidx.navigation.compose.rememberNavController
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme

object NestedRoutes {
    const val ROOT = "root"
    const val HOME_GRAPH = "home_graph"
    const val FEED = "feed"
    const val POST = "post"
    const val SETTINGS = "settings"
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                NestedNavigationDemoApp()
            }
        }
    }
}

@Composable
fun NestedNavigationDemoApp() {
    val navController = rememberNavController()

    Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
        Column(modifier = Modifier.padding(innerPadding)) {
            Text(
                "Nested Navigation",
                style = MaterialTheme.typography.titleMedium,
                modifier = Modifier.padding(16.dp)
            )
            NavHost(
                navController = navController,
                startDestination = NestedRoutes.HOME_GRAPH,
                modifier = Modifier.fillMaxSize()
            ) {
                navigation(
                    startDestination = NestedRoutes.FEED,
                    route = NestedRoutes.HOME_GRAPH
                ) {
                    composable(NestedRoutes.FEED) {
                        FeedScreen(
                            onOpenPost = { navController.navigate(NestedRoutes.POST) },
                            onOpenSettings = { navController.navigate(NestedRoutes.SETTINGS) }
                        )
                    }
                    composable(NestedRoutes.POST) {
                        PostScreen(onBack = { navController.popBackStack() })
                    }
                }
                composable(NestedRoutes.SETTINGS) {
                    SettingsScreen(onBack = { navController.popBackStack() })
                }
            }
        }
    }
}

@Composable
fun FeedScreen(onOpenPost: () -> Unit, onOpenSettings: () -> Unit) {
    NestedDemoColumn("Feed (nested start)", "Inside home_graph") {
        Button(onClick = onOpenPost, modifier = Modifier.fillMaxWidth()) { Text("Open Post (nested push)") }
        Button(onClick = onOpenSettings, modifier = Modifier.fillMaxWidth()) { Text("Open Settings (root level)") }
    }
}

@Composable
fun PostScreen(onBack: () -> Unit) {
    NestedDemoColumn("Post Detail", "Nested screen — pop goes to Feed") {
        Button(onClick = onBack) { Text("Back to Feed") }
    }
}

@Composable
fun SettingsScreen(onBack: () -> Unit) {
    NestedDemoColumn("Settings", "Root-level composable outside home_graph") {
        Button(onClick = onBack) { Text("Back") }
    }
}

@Composable
private fun NestedDemoColumn(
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

1. Paste code, run.
2. From Feed, open Post—back returns to Feed.
3. From Feed, open Settings—back returns to Feed (Settings is sibling route).

## 9. Expected Output

Feed screen as start. Post pushes within nested graph. Settings opens at root level of NavHost. Back stack behaves predictably per route level.

## 10. Practice Task

Add `popUpTo(NestedRoutes.FEED)` when leaving Post. Draw the graph on paper: root → home_graph → feed/post + settings. Combine with bottom nav from previous lesson mentally.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Show Post detail screen after navigating from Feed.

Suggested filename: `08-07-nested-navigation-basics.png`

## 13. Common Mistakes

- **Confusing nested route paths:** Navigate using full route or correct relative paths.
- **Same route names in different graphs:** Can collide—prefix or namespace routes.
- **Settings inside wrong graph:** Think about back behavior when placing routes.
- **Over-nesting early:** Start flat; nest when tabs need independent stacks.

## 14. Summary

Nested navigation uses `navigation { }` blocks inside `NavHost`—Compose's nested navigator. Child composables share the parent `NavController`. Plan graphs on paper first, same as structuring React Navigation app trees.
