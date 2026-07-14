# Common Navigation Mistakes

## 1. Goal

Recognize and avoid frequent Navigation Compose pitfalls that React Native developers hit when mapping React Navigation habits directly.

## 2. Why This Matters for React Native Developers

Many bugs are ecosystem-specific: double NavControllers, wrong popUpTo, arguments encoded wrong, or tab stacks that grow forever. A guided "mistakes lab" saves hours of confusing back-stack behavior.

## 3. React Native Mental Model

Common RN mistakes: not passing params, nested navigators with same screen names, forgetting `navigation.reset` on logout, and using `navigate` when `goBack` is intended.

## 4. Jetpack Compose Mental Model

Compose adds: unbounded NavHosts, missing `launchSingleTop` on tabs, passing NavController everywhere, encoding complex objects in routes, and creating NavController inside child composables.

This lesson demonstrates wrong vs right patterns side by side.

## 5. React Native vs Jetpack Compose Comparison

| Mistake | React Navigation symptom | Navigation Compose symptom |
|---|---|---|
| Duplicate navigate | Multiple same screens on stack | Same—fix with singleTop / launchSingleTop |
| Logout not resetting | Can back to authed screens | Same—popUpTo inclusive |
| Params typo | undefined params | Crash or default arg value |
| Navigator in navigator confusion | Wrong screen opens | Wrong graph / route collision |
| State in route object | Huge serialisation | TransactionTooLarge / URL limits |
| Back handler conflict | Custom BackHandler loop | `BackHandler` + NavHost fight |

## 6. Code Practice Setup

- **File:** Replace `MainActivity.kt`.
- **Package:** `com.example.rncomposeworkbook`.
- **Gradle dependency:**

  ```kotlin
  implementation("androidx.navigation:navigation-compose:2.8.4")
  ```

- **Action:** Sync Gradle, paste Section 7, **Run**. Read mistake comments in code carefully.

## 7. Copy-Paste Working Code

**File: `MainActivity.kt`** — interactive demo explaining fixes for common mistakes.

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
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.verticalScroll
import androidx.compose.material3.Button
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.compose.currentBackStackEntryAsState
import androidx.navigation.compose.rememberNavController
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme

object MistakeRoutes {
    const val GUIDE = "mistake_guide"
    const val DETAIL = "mistake_detail"
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                CommonMistakesDemoApp()
            }
        }
    }
}

@Composable
fun CommonMistakesDemoApp() {
    val navController = rememberNavController()
    val entry by navController.currentBackStackEntryAsState()
    var duplicateCount = 0

    Scaffold(
        topBar = {
            Text(
                "Route: ${entry?.destination?.route} | Stack depth grows if you duplicate-navigate",
                style = MaterialTheme.typography.bodySmall,
                modifier = Modifier.padding(16.dp)
            )
        }
    ) { innerPadding ->
        NavHost(
            navController = navController,
            startDestination = MistakeRoutes.GUIDE,
            modifier = Modifier.padding(innerPadding)
        ) {
            composable(MistakeRoutes.GUIDE) {
                MistakesGuideScreen(
                    onWrongDuplicateNav = {
                        duplicateCount++
                        navController.navigate(MistakeRoutes.DETAIL)
                    },
                    onCorrectSingleTopNav = {
                        navController.navigate(MistakeRoutes.DETAIL) {
                            launchSingleTop = true
                        }
                    },
                    onLogoutSimulation = {
                        navController.navigate(MistakeRoutes.GUIDE) {
                            popUpTo(MistakeRoutes.GUIDE) { inclusive = true }
                            launchSingleTop = true
                        }
                    }
                )
            }
            composable(MistakeRoutes.DETAIL) {
                DetailMistakeScreen(onBack = { navController.popBackStack() })
            }
        }
    }
}

@Composable
fun MistakesGuideScreen(
    onWrongDuplicateNav: () -> Unit,
    onCorrectSingleTopNav: () -> Unit,
    onLogoutSimulation: () -> Unit
) {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .verticalScroll(rememberScrollState())
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        Text("Common Navigation Mistakes", style = MaterialTheme.typography.headlineSmall)

        MistakeCard(
            title = "1. Duplicate destinations",
            wrong = "navigate(detail) repeatedly — stack grows",
            fix = "launchSingleTop = true"
        )
        Button(onClick = onWrongDuplicateNav, modifier = Modifier.fillMaxWidth()) {
            Text("❌ Wrong: push Detail again")
        }
        Button(onClick = onCorrectSingleTopNav, modifier = Modifier.fillMaxWidth()) {
            Text("✓ Correct: launchSingleTop")
        }

        MistakeCard(
            title = "2. Logout without clearing stack",
            wrong = "navigate(login) — authed screens stay in back stack",
            fix = "popUpTo(start) { inclusive = true }"
        )
        Button(onClick = onLogoutSimulation, modifier = Modifier.fillMaxWidth()) {
            Text("✓ Simulate logout reset")
        )

        MistakeCard(
            title = "3. NavController in ViewModel",
            wrong = "Hold NavController in VM — memory leak",
            fix = "Emit one-shot nav events to composable"
        )

        MistakeCard(
            title = "4. Huge route arguments",
            wrong = "Pass entire JSON user in URL",
            fix = "Pass id only; load from repo"
        )

        MistakeCard(
            title = "5. Typos in route strings",
            wrong = "navigate(\"detial\")",
            fix = "Use AppRoutes constants"
        )

        MistakeCard(
            title = "6. Multiple rememberNavController()",
            wrong = "New controller per screen",
            fix = "One controller at NavHost level"
        )
    }
}

@Composable
private fun MistakeCard(title: String, wrong: String, fix: String) {
    Column(modifier = Modifier.padding(vertical = 4.dp)) {
        Text(title, style = MaterialTheme.typography.titleSmall)
        Text("Wrong: $wrong", style = MaterialTheme.typography.bodySmall)
        Text("Fix: $fix", style = MaterialTheme.typography.bodySmall, color = MaterialTheme.colorScheme.primary)
    }
}

@Composable
fun DetailMistakeScreen(onBack: () -> Unit) {
    Column(
        modifier = Modifier.fillMaxSize().padding(24.dp),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = androidx.compose.ui.Alignment.CenterHorizontally
    ) {
        Text("Detail", style = MaterialTheme.typography.headlineMedium)
        Text("Press back multiple times if you duplicated pushes", style = MaterialTheme.typography.bodyMedium)
        Button(onClick = onBack) { Text("Pop back") }
    }
}
```

## 8. How to Run

1. Paste code, run.
2. Tap wrong duplicate button several times, open Detail, press back repeatedly—feel deep stack.
3. Compare with launchSingleTop behavior.
4. Read all mistake cards on guide screen.

## 9. Expected Output

Scrollable guide listing six common mistakes with demo buttons. Duplicate navigate creates multiple Detail entries on stack; launchSingleTop reuses existing Detail.

## 10. Practice Task

Intentionally cause each mistake in a scratch branch, then fix. Write your own "mistake 7" based on something you hit during this chapter. Document fix in Practice Area.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Capture the mistakes guide screen showing at least three mistake cards.

Suggested filename: `08-10-common-navigation-mistakes.png`

## 13. Common Mistakes

Yes—meta section:

- **Ignoring this lesson entirely:** Most navigation bugs are repeat offenders listed here.
- **Using navigate for back:** Call `popBackStack()` instead.
- **Not testing system back after logout reset:** Always verify back exits app or goes to expected screen.
- **Copying NavHost from tutorial without Gradle dep:** Sync failures cascade.

## 14. Summary

Navigation Compose fails in predictable ways: duplicate routes, uncleared stacks on logout, NavController in ViewModels, fat arguments, and typos. Fix with `launchSingleTop`, proper `popUpTo`, route constants, id-only args, and single hoisted NavController. Your React Navigation instincts apply—just learn Compose's specific APIs and pitfalls.
