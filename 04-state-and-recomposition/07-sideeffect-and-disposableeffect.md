# SideEffect and DisposableEffect

## 1. Goal

Learn when to use `SideEffect` for non-suspending post-composition work and `DisposableEffect` for setup/cleanup pairs—mapping to React's `useEffect` with and without cleanup functions.

## 2. Why This Matters for React Native Developers

Not every side effect is async. Updating a non-Compose object, syncing with analytics, or registering/unregistering listeners requires different effect types. Compose splits these concerns more explicitly than React's single `useEffect`.

## 3. React Native Mental Model

```tsx
// Effect with cleanup (like addEventListener)
useEffect(() => {
  const subscription = AppState.addEventListener("change", handleChange);
  return () => subscription.remove(); // cleanup on unmount
}, []);

// Effect without cleanup (sync side effect)
useEffect(() => {
  document.title = `Count: ${count}`;
});
```

One hook handles both patterns via optional return function.

## 4. Jetpack Compose Mental Model

```kotlin
// Setup + cleanup (like useEffect with return)
DisposableEffect(lifecycleOwner) {
    val observer = LifecycleEventObserver { _, event -> /* handle */ }
    lifecycleOwner.lifecycle.addObserver(observer)
    onDispose {
        lifecycleOwner.lifecycle.removeObserver(observer)
    }
}

// Non-suspending post-composition sync (like useEffect without cleanup)
SideEffect {
    // Runs after every successful recomposition
    analytics.logScreenView("Home")
}
```

`DisposableEffect` = setup + `onDispose` cleanup. `SideEffect` = fire-and-forget sync work after recomposition.

## 5. React Native vs Jetpack Compose Comparison

| Pattern | React Native | Jetpack Compose |
|---|---|---|
| Setup + cleanup | `useEffect(() => { return cleanup }, [])` | `DisposableEffect(key) { onDispose { } }` |
| Sync side effect | `useEffect(() => { sync() })` | `SideEffect { sync() }` |
| Async side effect | `useEffect` with async | `LaunchedEffect` |
| Re-run on change | Dependency array | Effect key parameter |
| Cleanup timing | Before re-run or unmount | `onDispose` before re-run or leave |
| Publisher subscribe | `useEffect` + cleanup | `DisposableEffect` + `onDispose` |

## 6. Code Practice Setup

- **File:** Replace entire `MainActivity.kt`.
- **Package:** `com.example.rncomposeworkbook`.
- **Action:** Paste Section 7, fix package/theme, click **Run**. Watch Logcat for effect logs.

## 7. Copy-Paste Working Code

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import android.util.Log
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
import androidx.compose.runtime.DisposableEffect
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.runtime.SideEffect
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme

private const val TAG = "Effects"

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    SideEffectDemo(
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@Composable
fun SideEffectDemo(modifier: Modifier = Modifier) {
    var count by remember { mutableIntStateOf(0) }
    var isSubscribed by remember { mutableStateOf(false) }
    var effectLog by remember { mutableStateOf(listOf<String>()) }

    // SideEffect — runs after every successful recomposition
    SideEffect {
        Log.d(TAG, "SideEffect: count is now $count")
    }

    // DisposableEffect — setup + cleanup when isSubscribed changes
    DisposableEffect(isSubscribed) {
        if (isSubscribed) {
            val entry = "Subscribed at count=$count"
            Log.d(TAG, "DisposableEffect ON: $entry")
            effectLog = effectLog + entry
        }
        onDispose {
            if (isSubscribed) {
                val entry = "Unsubscribed at count=$count"
                Log.d(TAG, "DisposableEffect OFF: $entry")
                effectLog = effectLog + entry
            }
        }
    }

    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(
            text = "SideEffect & DisposableEffect",
            style = MaterialTheme.typography.headlineSmall
        )
        Text(
            text = "Count: $count",
            style = MaterialTheme.typography.displaySmall
        )

        Button(onClick = { count++ }) { Text("Increment") }

        Button(onClick = { isSubscribed = !isSubscribed }) {
            Text(if (isSubscribed) "Unsubscribe" else "Subscribe")
        }

        Text(
            text = "Subscription: ${if (isSubscribed) "ON" else "OFF"}",
            style = MaterialTheme.typography.titleMedium,
            color = if (isSubscribed) MaterialTheme.colorScheme.primary
            else MaterialTheme.colorScheme.onSurfaceVariant
        )

        Text("Effect Log:", style = MaterialTheme.typography.titleSmall)
        effectLog.takeLast(4).forEach { entry ->
            Text(
                text = "• $entry",
                style = MaterialTheme.typography.bodySmall,
                color = MaterialTheme.colorScheme.onSurfaceVariant
            )
        }

        Text(
            text = "Check Logcat (tag: Effects) for SideEffect and DisposableEffect logs.",
            style = MaterialTheme.typography.bodySmall
        )
    }
}

@Preview(showBackground = true)
@Composable
private fun SideEffectDemoPreview() {
    RNComposeWorkbookTheme {
        SideEffectDemo()
    }
}
```

## 8. How to Run

1. Replace `MainActivity.kt` with the code above.
2. Open Logcat and filter by `Effects`.
3. Run the app, tap Increment and Subscribe/Unsubscribe, observing logs and the on-screen effect log.

## 9. Expected Output

A counter with Subscribe/Unsubscribe toggle. Incrementing logs SideEffect entries in Logcat. Toggling subscription logs setup/cleanup via DisposableEffect and adds entries to the on-screen effect log list.

## 10. Practice Task

Add a `DisposableEffect(Unit)` that logs `"Screen entered"` on mount and `"Screen left"` in `onDispose`. Simulate leaving by toggling a `showScreen` boolean that conditionally renders the demo.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified code here.
```

### What I Changed

- 

## 12. Screenshot Proof

Screenshot showing the effect log with subscribe/unsubscribe entries.

Suggested filename: `04-07-sideeffect-disposableeffect.png`

## 13. Common Mistakes

- **Using SideEffect for cleanup:** It has no cleanup—use `DisposableEffect`.
- **Using DisposableEffect for async work:** Use `LaunchedEffect` for coroutines.
- **Heavy work in SideEffect:** It runs after every recomposition—keep it lightweight.
- **Forgetting `onDispose` block:** Without it, listeners leak when the composable leaves.

## 14. Summary

Compose provides specialized effect composables: `SideEffect` for lightweight sync work after recomposition, `DisposableEffect` for setup/cleanup pairs (like `useEffect` with a return function), and `LaunchedEffect` for async coroutine work. Choose the right effect type for the job.
