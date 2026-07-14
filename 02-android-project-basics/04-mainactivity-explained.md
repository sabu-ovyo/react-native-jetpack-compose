# MainActivity Explained

## 1. Goal

Understand `MainActivity` as the Android entry point that hosts Jetpack Compose—directly analogous to registering and rendering your root component in React Native.

## 2. Why This Matters for React Native Developers

RN registers the root component:

```typescript
AppRegistry.registerComponent('MyApp', () => App);
```

Android launches an **Activity**; Compose apps call `setContent { }` to mount the UI tree. Every workbook lesson touches `MainActivity`; knowing `onCreate`, `setContent`, and `ComponentActivity` prevents copy-paste confusion.

## 3. React Native Mental Model

```typescript
// index.js
import { AppRegistry } from 'react-native';
import App from './App';
AppRegistry.registerComponent(appName, () => App);
```

```tsx
export default function App() {
  return <NavigationContainer>...</NavigationContainer>;
}
```

Native `MainActivity` (RN) subclasses `ReactActivity` and delegates to JS— you rarely edit it in Expo.

## 4. Jetpack Compose Mental Model

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            AppTheme {
                RootScreen()
            }
        }
    }
}
```

- **`ComponentActivity`** — AndroidX activity with Compose integration
- **`onCreate`** — first setup (like native shell before JS bridge)
- **`setContent`** — compose UI root (your `App()`)
- **`enableEdgeToEdge`** — draw behind system bars (modern default)

## 5. React Native vs Jetpack Compose Comparison

| Piece | React Native | Compose MainActivity |
|-------|--------------|----------------------|
| Root registration | `AppRegistry` | Manifest `MAIN` intent on Activity |
| UI root | `App` component | `setContent { }` lambda |
| Theme provider | `ThemeProvider` / Paper | `MaterialTheme` / custom theme composable |
| Lifecycle | React + RN bridge | `Activity` lifecycle + Compose |
| File location | `App.tsx` | `MainActivity.kt` |
| RN template activity | `ReactActivity` | `ComponentActivity` |

## 6. Code Practice Setup

Open `app/src/main/AndroidManifest.xml` and confirm `MainActivity` has `MAIN` + `LAUNCHER` intent filter (next lesson deepens manifest).

## 7. Copy-Paste Working Code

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
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RnComposeWorkbookTheme

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RnComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    MainActivityExplainedScreen(Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
private fun MainActivityExplainedScreen(modifier: Modifier = Modifier) {
    val steps = listOf(
        "1. Android launches MainActivity (see Manifest)",
        "2. onCreate() runs once per creation",
        "3. setContent { } mounts Compose tree",
        "4. Root composable = your App.tsx equivalent"
    )
    Column(
        modifier = modifier.padding(24.dp).fillMaxSize(),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        Text("MainActivity Explained", style = MaterialTheme.typography.headlineMedium)
        steps.forEach { Text(it) }
    }
}
```

## 8. How to Run

Run ▶; rotate emulator optional—note activity may recreate (configuration change) depending on settings.

## 9. Expected Output

Four-step explanation on screen; Material 3 scaffold with edge-to-edge insets applied via padding.

## 10. Practice Task

1. Extract root UI into `@Composable fun WorkbookApp()` in same file; call it from `setContent`.
2. Add `Text` in `WorkbookApp` showing `Activity: MainActivity`.
3. Open manifest; confirm `.MainActivity` entry—note full name in Section 11.
4. Screenshot.

## 11. Practice Area

### My Practiced Code

```kotlin


```

### What I Changed

- 
- 
- 

## 12. Screenshot Proof

**Filename:** `02-android-project-basics-04-mainactivity-explained.png`

## 13. Common Mistakes

- **Putting all UI logic inside `onCreate` without composables** — keep UI in `@Composable` functions.
- **Removing `super.onCreate`** — crashes activity.
- **Multiple `setContent` calls** — only one root per activity.
- **Editing RN `ReactActivity` expectations** — Compose uses `ComponentActivity`.
- **Huge MainActivity file forever** — extract screens to other files as you grow (later lessons).

## 14. Summary

`MainActivity` + `setContent` is how Android mounts your Compose app—replace mental image of `AppRegistry.registerComponent` + `<App />`. Workbook code swaps the composable inside `setContent` while activity shell stays familiar.
