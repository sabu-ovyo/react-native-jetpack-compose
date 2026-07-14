# Install Navigation Compose

## 1. Goal

Add Navigation Compose to your project correctly—Gradle dependencies, sync, and a minimal `NavHost` smoke test.

## 2. Why This Matters for React Native Developers

RN installs `@react-navigation/native` and platform packages via npm. Android uses Gradle dependencies instead. Getting the dependency and BOM version right once prevents cryptic "Unresolved reference: NavHost" errors across all navigation lessons.

## 3. React Native Mental Model

```bash
npm install @react-navigation/native @react-navigation/native-stack
npx expo install react-native-screens react-native-safe-area-context
```

Then wrap app in `NavigationContainer`.

## 4. Jetpack Compose Mental Model

Add `androidx.navigation:navigation-compose` to Gradle, sync project, import `androidx.navigation.compose.*`, and place `NavHost` in `setContent`.

No separate npm peer deps—Navigation Compose integrates with Compose BOM.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Navigation | Navigation Compose |
|---|---|---|
| Package manager | npm / yarn | Gradle (Maven) |
| Core library | `@react-navigation/native` | `navigation-compose` |
| Stack navigator | `@react-navigation/native-stack` | Built into navigation-compose |
| Install verification | Run app, navigate | Sync Gradle + minimal NavHost |
| Version alignment | Expo SDK pins versions | Compose BOM or explicit version |
| Autolinking | Expo / RN CLI | Gradle handles Android AAR |

## 6. Code Practice Setup

- **Package:** `com.example.rncomposeworkbook`.
- **Step 1 — Version catalog** (`gradle/libs.versions.toml`):

  ```toml
  [versions]
  navigationCompose = "2.8.4"

  [libraries]
  androidx-navigation-compose = { group = "androidx.navigation", name = "navigation-compose", version.ref = "navigationCompose" }
  ```

- **Step 2 — App module** (`app/build.gradle.kts`):

  ```kotlin
  dependencies {
      // ... existing compose dependencies ...
      implementation(libs.androidx.navigation.compose)
  }
  ```

- **Alternative without catalog** — add directly in `app/build.gradle.kts`:

  ```kotlin
  dependencies {
      implementation("androidx.navigation:navigation-compose:2.8.4")
  }
  ```

- **Step 3:** Click **Sync Now** in Android Studio.
- **Step 4:** Replace `MainActivity.kt` with Section 7 code and **Run**.

## 7. Copy-Paste Working Code

**File: `MainActivity.kt`** — minimal post-install verification NavHost.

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
                InstallNavSmokeTestApp()
            }
        }
    }
}

@Composable
fun InstallNavSmokeTestApp() {
    val navController = rememberNavController()

    Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
        NavHost(
            navController = navController,
            startDestination = "smoke_test",
            modifier = Modifier.padding(innerPadding)
        ) {
            composable("smoke_test") {
                SmokeTestScreen()
            }
        }
    }
}

@Composable
fun SmokeTestScreen() {
    Column(
        modifier = Modifier.fillMaxSize().padding(24.dp),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text("Navigation Compose installed ✓", style = MaterialTheme.typography.headlineSmall)
        Text(
            "If you see this, Gradle sync succeeded.",
            style = MaterialTheme.typography.bodyLarge
        )
        Text(
            "nav-compose 2.8.x + NavHost working",
            style = MaterialTheme.typography.bodyMedium
        )
    }
}

@Preview(showBackground = true)
@Composable
private fun SmokeTestPreview() {
    RNComposeWorkbookTheme {
        SmokeTestScreen()
    }
}
```

## 8. How to Run

1. Apply Gradle changes from Section 6.
2. Wait for sync to finish without errors.
3. Paste `MainActivity.kt` code and run.
4. Confirm smoke test screen appears.

## 9. Expected Output

Centered text confirming Navigation Compose is installed. No compile errors on `NavHost`, `rememberNavController`, or `composable`.

## 10. Practice Task

Check **Project Structure → Dependencies** for `navigation-compose`. Bump version to latest stable in catalog and resync. Add a log in `onCreate` printing `"Nav ready"`.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Screenshot the running smoke test screen and optionally Android Studio Gradle sync success.

Suggested filename: `08-02-install-navigation-compose.png`

## 13. Common Mistakes

- **Dependency in wrong module:** Must be in `app/build.gradle.kts`, not root project.
- **Forgetting sync:** Imports stay red until Gradle sync completes.
- **Mixing old navigation-fragment with compose:** Use `navigation-compose` artifact specifically.
- **Version conflict with Compose BOM:** Prefer BOM-aligned navigation version from Android release notes.

## 14. Summary

Installing Navigation Compose is a one-time Gradle step: add `navigation-compose` dependency, sync, verify with a minimal `NavHost`. After that, all navigation patterns work like React Navigation—without npm or autolinking.
