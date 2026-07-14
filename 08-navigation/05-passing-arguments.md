# Passing Arguments

## 1. Goal

Pass data between screens via navigation arguments—the Compose equivalent of React Navigation route params.

## 2. Why This Matters for React Native Developers

Detail screens need ids, titles, or full objects. RN passes `navigation.navigate("Detail", { userId: 42 })` and reads via `route.params`. Compose encodes args in the route pattern `"detail/{userId}"` and reads with `NavBackStackEntry.arguments` or type-safe APIs.

## 3. React Native Mental Model

```tsx
navigation.navigate("UserDetail", { userId: 42, userName: "Alice" });

// In Detail screen:
const { userId, userName } = route.params;
```

## 4. Jetpack Compose Mental Model

```kotlin
composable(
    route = "detail/{userId}",
    arguments = listOf(navArgument("userId") { type = NavType.IntType })
) { backStackEntry ->
    val userId = backStackEntry.arguments?.getInt("userId") ?: 0
    DetailScreen(userId = userId)
}

navController.navigate("detail/42")
```

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Navigation | Navigation Compose |
|---|---|---|
| Pass params | Second arg to navigate | Embedded in route string |
| Define schema | Implicit TS types | `navArgument` with `NavType` |
| Read params | `route.params` | `backStackEntry.arguments` |
| Optional params | Undefined checks | `defaultValue` on navArgument |
| Complex objects | JSON serialize / global state | JSON route arg, ViewModel, or shared repo |
| Query-style | Less common | `"search?query={q}"` pattern |

## 6. Code Practice Setup

- **File:** Replace `MainActivity.kt`.
- **Package:** `com.example.rncomposeworkbook`.
- **Gradle dependency:**

  ```kotlin
  implementation("androidx.navigation:navigation-compose:2.8.4")
  ```

- **Action:** Sync Gradle, paste Section 7, **Run**.

## 7. Copy-Paste Working Code

**File: `MainActivity.kt`** — list screen navigates to detail with userId and userName args.

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.Button
import androidx.compose.material3.HorizontalDivider
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.navigation.NavType
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.compose.rememberNavController
import androidx.navigation.navArgument
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme
import java.net.URLEncoder
import java.nio.charset.StandardCharsets

object ArgRoutes {
    const val USER_LIST = "users"
    const val USER_DETAIL = "user/{userId}/{userName}"
    fun userDetail(userId: Int, userName: String): String {
        val encoded = URLEncoder.encode(userName, StandardCharsets.UTF_8.toString())
        return "user/$userId/$encoded"
    }
}

data class User(val id: Int, val name: String)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                PassingArgumentsDemoApp()
            }
        }
    }
}

private val demoUsers = listOf(
    User(1, "Alice Chen"),
    User(2, "Bob Smith"),
    User(3, "Carol Diaz")
)

@Composable
fun PassingArgumentsDemoApp() {
    val navController = rememberNavController()

    Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
        NavHost(
            navController = navController,
            startDestination = ArgRoutes.USER_LIST,
            modifier = Modifier.padding(innerPadding)
        ) {
            composable(ArgRoutes.USER_LIST) {
                UserListScreen(
                    users = demoUsers,
                    onUserClick = { user ->
                        navController.navigate(ArgRoutes.userDetail(user.id, user.name))
                    }
                )
            }
            composable(
                route = ArgRoutes.USER_DETAIL,
                arguments = listOf(
                    navArgument("userId") { type = NavType.IntType },
                    navArgument("userName") { type = NavType.StringType }
                )
            ) { backStackEntry ->
                val userId = backStackEntry.arguments?.getInt("userId") ?: -1
                val userName = backStackEntry.arguments?.getString("userName") ?: "Unknown"
                UserDetailScreen(
                    userId = userId,
                    userName = userName,
                    onBack = { navController.popBackStack() }
                )
            }
        }
    }
}

@Composable
fun UserListScreen(users: List<User>, onUserClick: (User) -> Unit) {
    Column {
        Text(
            "Passing Arguments",
            style = MaterialTheme.typography.headlineSmall,
            modifier = Modifier.padding(16.dp)
        )
        LazyColumn {
            items(users, key = { it.id }) { user ->
                Text(
                    text = user.name,
                    style = MaterialTheme.typography.bodyLarge,
                    modifier = Modifier
                        .fillMaxWidth()
                        .clickable { onUserClick(user) }
                        .padding(16.dp)
                )
                HorizontalDivider()
            }
        }
    }
}

@Composable
fun UserDetailScreen(userId: Int, userName: String, onBack: () -> Unit) {
    Column(modifier = Modifier.fillMaxSize().padding(24.dp)) {
        Text("User Detail", style = MaterialTheme.typography.headlineMedium)
        Text("ID: $userId", style = MaterialTheme.typography.bodyLarge)
        Text("Name: $userName", style = MaterialTheme.typography.bodyLarge)
        Button(onClick = onBack, modifier = Modifier.padding(top = 16.dp)) {
            Text("Back")
        }
    }
}
```

## 8. How to Run

1. Paste code, sync Gradle, run.
2. Tap a user name in the list.
3. Detail screen shows id and name from route args.

## 9. Expected Output

User list with three names. Tapping navigates to detail with correct id and decoded name. Back returns to list.

## 10. Practice Task

Add optional argument `?from=list` using default value. Pass only primitive ids and load user from in-memory map on detail screen (better pattern for large objects).

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Capture detail screen showing passed userId and userName.

Suggested filename: `08-05-passing-arguments.png`

## 13. Common Mistakes

- **Special chars in string args:** URL-encode names with spaces/symbols.
- **Passing large JSON in routes:** Use id + repository lookup instead.
- **Wrong NavType:** String vs Int mismatch causes runtime crash.
- **Nullable args without defaults:** Provide `defaultValue` or handle null.

## 14. Summary

Navigation Compose embeds arguments in route templates `"detail/{id}"` instead of RN's params object. Define `navArgument` types, build routes with helper functions, read from `backStackEntry.arguments`. Pass ids, not whole objects, for production apps.
