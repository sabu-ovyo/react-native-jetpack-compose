# Safe Area vs System Bars

## 1. Goal

Understand how Compose handles system bars (status bar, navigation bar) and safe area insets—equivalent to React Native's `SafeAreaView` and `useSafeAreaInsets`—using `Scaffold`, `WindowInsets`, and `enableEdgeToEdge`.

## 2. Why This Matters for React Native Developers

Drawing behind the status bar or having content hidden under the navigation bar are common issues. React Native uses `SafeAreaView` or `react-native-safe-area-context`. Compose uses `WindowInsets`, `Scaffold` padding, and edge-to-edge APIs.

## 3. React Native Mental Model

```tsx
import { SafeAreaView } from "react-native-safe-area-context";

function Screen() {
  return (
    <SafeAreaView style={{ flex: 1 }}>
      <View style={{ flex: 1, padding: 16 }}>
        <Text>Content respects notches and system bars</Text>
      </View>
    </SafeAreaView>
  );
}
```

SafeAreaView automatically adds padding for system UI overlaps.

## 4. Jetpack Compose Mental Model

```kotlin
// Modern approach — edge-to-edge with Scaffold handling insets
enableEdgeToEdge() // in Activity onCreate

Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
    Column(Modifier.padding(innerPadding)) {
        Text("Content respects system bars via innerPadding")
    }
}

// Manual inset control
Column(Modifier.statusBarsPadding().navigationBarsPadding()) {
    Text("Manual safe area padding")
}
```

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Safe area wrapper | `SafeAreaView` | `Scaffold` innerPadding |
| Get inset values | `useSafeAreaInsets()` | `WindowInsets` via modifiers |
| Status bar padding | Automatic in SafeAreaView | `Modifier.statusBarsPadding()` |
| Navigation bar padding | Automatic | `Modifier.navigationBarsPadding()` |
| Edge-to-edge | Manual / Expo config | `enableEdgeToEdge()` in Activity |
| Display cutout (notch) | SafeAreaView handles | `WindowInsets.displayCutout` |
| Immersive mode | StatusBar API | `WindowCompat` + insets |

## 6. Code Practice Setup

- **File:** Replace entire `MainActivity.kt`.
- **Package:** `com.example.rncomposeworkbook`.
- **Action:** Paste Section 7, fix package/theme, click **Run**.

## 7. Copy-Paste Working Code

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.background
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.navigationBarsPadding
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.statusBarsPadding
import androidx.compose.material3.ExperimentalMaterial3Api
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.material3.TopAppBar
import androidx.compose.material3.TopAppBarDefaults
import androidx.compose.runtime.Composable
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
                SafeAreaDemo()
            }
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun SafeAreaDemo() {
    Scaffold(
        modifier = Modifier.fillMaxSize(),
        topBar = {
            TopAppBar(
                title = { Text("Safe Area vs System Bars") },
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = MaterialTheme.colorScheme.primary,
                    titleContentColor = MaterialTheme.colorScheme.onPrimary
                )
            )
        }
    ) { innerPadding ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(innerPadding)
        ) {
            Text(
                text = "Scaffold innerPadding handles top bar + system insets.",
                modifier = Modifier.padding(16.dp),
                style = MaterialTheme.typography.bodyMedium
            )

            // Manual safe area demo — colored bars show inset areas
            Box(
                modifier = Modifier
                    .fillMaxWidth()
                    .statusBarsPadding()
                    .background(MaterialTheme.colorScheme.errorContainer)
                    .padding(8.dp)
            ) {
                Text(
                    "statusBarsPadding() — below status bar",
                    style = MaterialTheme.typography.labelMedium
                )
            }

            Column(
                modifier = Modifier
                    .weight(1f)
                    .padding(16.dp)
            ) {
                Text("Main content area", style = MaterialTheme.typography.titleLarge)
                Text(
                    "This content is safely inside Scaffold padding.\n" +
                        "enableEdgeToEdge() draws behind system bars.\n" +
                        "Scaffold innerPadding keeps content readable.",
                    style = MaterialTheme.typography.bodyMedium
                )
            }

            Box(
                modifier = Modifier
                    .fillMaxWidth()
                    .navigationBarsPadding()
                    .background(MaterialTheme.colorScheme.tertiaryContainer)
                    .padding(8.dp)
            ) {
                Text(
                    "navigationBarsPadding() — above nav bar",
                    style = MaterialTheme.typography.labelMedium
                )
            }
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Preview(showBackground = true)
@Composable
private fun SafeAreaDemoPreview() {
    RNComposeWorkbookTheme {
        SafeAreaDemo()
    }
}
```

## 8. How to Run

1. Replace `MainActivity.kt` with the code above.
2. Fix package and theme import.
3. Run on emulator or device—prefer one with a visible navigation bar or notch.

## 9. Expected Output

A screen with a top app bar, a red-tinted status bar padding indicator at the top of content, main content in the middle, and a tertiary-colored navigation bar padding indicator at the bottom. Content does not overlap system UI.

## 10. Practice Task

Remove `enableEdgeToEdge()` from `onCreate` and observe the difference. Re-add it and apply `Modifier.systemBarsPadding()` to the entire content Column instead of using Scaffold innerPadding.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified code here.
```

### What I Changed

- 

## 12. Screenshot Proof

Screenshot showing the safe area indicators and content not hidden under system bars.

Suggested filename: `05-07-safe-area-vs-system-bars.png`

## 13. Common Mistakes

- **Not using innerPadding from Scaffold:** Content renders under the app bar.
- **Double-applying insets:** Scaffold innerPadding + manual statusBarsPadding adds too much space.
- **Forgetting enableEdgeToEdge:** Without it, the app won't draw edge-to-edge on modern Android.
- **Ignoring display cutout on notched devices:** Test on a Pixel or iPhone-style emulator with a notch.

## 14. Summary

Compose handles safe areas through `Scaffold`'s `innerPadding`, `enableEdgeToEdge()`, and inset modifiers like `statusBarsPadding()` and `navigationBarsPadding()`. This replaces React Native's `SafeAreaView`—always apply inset padding so content stays readable behind system bars.
