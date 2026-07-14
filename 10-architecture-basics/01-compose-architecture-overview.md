# Compose Architecture Overview

## 1. Goal

See the standard layer diagram for Compose apps—UI, ViewModel, Repository, data sources—and understand where each piece you built in the networking section fits.

## 2. Why This Matters for React Native Developers

RN apps often evolve from “fetch in `useEffect`” to hooks + context + Redux/Zustand. Android Compose teams converge on **MVVM** with optional clean architecture layers. Knowing the map upfront stops you from putting API calls inside composables (the same smell as fetch inside render).

## 3. React Native Mental Model

```
Screen Component
  → custom hook (usePosts)
    → service / API module
      → fetch / Axios
```

Optional: global store (Redux), React Query cache.

## 4. Jetpack Compose Mental Model

```
Composable Screen
  → ViewModel (StateFlow)
    → Repository
      → Retrofit API / Room / DataStore
```

Unidirectional data flow: events up, state down.

## 5. React Native vs Jetpack Compose Comparison

| Layer | React Native | Compose / Android |
|-------|--------------|-------------------|
| UI | Function components | `@Composable` functions |
| State holder | `useState`, hook | `ViewModel` + `StateFlow` |
| Side effects | `useEffect` | `viewModelScope.launch`, `LaunchedEffect` |
| Data access | Service modules | `Repository` |
| DI | Manual imports, context | Hilt / manual constructor injection |
| Navigation | React Navigation | Navigation Compose |

## 6. Code Practice Setup

1. Reuse `PostsScreen`, `PostsViewModel`, `PostsRepository` from section 09.
2. Add package `com.example.rncomposeworkbook.ui.overview` with a diagram composable (text-based).
3. No new Gradle dependencies required.

## 7. Copy-Paste Working Code

**`app/src/main/java/com/example/rncomposeworkbook/ui/overview/ArchitectureDemoScreen.kt`**

```kotlin
package com.example.rncomposeworkbook.ui.overview

import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

@Composable
fun ArchitectureDemoScreen() {
    Column(Modifier.fillMaxSize().padding(24.dp)) {
        Text("Compose Architecture Layers", style = MaterialTheme.typography.headlineSmall)
        Text(
            """
            UI (Composable)
              ↑ state / ↓ events
            ViewModel (StateFlow)
              ↑ suspend calls
            Repository
              ↑ HTTP / DB
            Data sources (Retrofit, Room, DataStore)
            """.trimIndent(),
            style = MaterialTheme.typography.bodyMedium
        )
    }
}
```

**`MainActivity.kt`:**

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.material3.MaterialTheme
import com.example.rncomposeworkbook.ui.overview.ArchitectureDemoScreen

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                ArchitectureDemoScreen()
            }
        }
    }
}
```

## 8. How to Run

Run the app and read the on-screen layer diagram. Open `PostsViewModel.kt` side-by-side and trace how it matches the diagram.

## 9. Expected Output

Screen listing the four layers from UI down to data sources.

## 10. Practice Task

1. Draw the same diagram on paper for your RN app (if you have one) and label equivalents.
2. List which files in your project belong to each layer.
3. Identify one place where networking leaked into UI and move it behind ViewModel.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot architecture text screen + Project view with `ui/`, `data/` folders visible.

Save as: `screenshots/10-architecture/01-architecture-overview.png`

## 13. Common Mistakes

- **API calls in `@Composable`** — use ViewModel.
- **ViewModel referencing `Context` for API** — use repository/interfaces.
- **Repository returning `@Composable` content** — repositories are data-only.
- **Skipping ViewModel “because screen is small”** — pattern pays off when screen grows.

## 14. Summary

Compose architecture is layered: Composables render, ViewModels hold UI state and coroutines, repositories fetch data. It parallels mature RN structure (screen → hook → service) with stronger platform conventions and `StateFlow` instead of scattered `useState`.
