# LaunchedEffect vs useEffect

## 1. Goal

Learn how `LaunchedEffect` runs suspend side effects in Compose—equivalent to React's `useEffect`—with keyed restarts, coroutine scope, and proper cancellation when the composable leaves the screen.

## 2. Why This Matters for React Native Developers

Fetching data, starting timers, and subscribing to events are side effects that don't belong in render. React uses `useEffect`; Compose uses effect composables like `LaunchedEffect`. The keyed restart model is similar to the dependency array.

## 3. React Native Mental Model

```tsx
function UserProfile({ userId }: { userId: string }) {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    setLoading(true);
    fetchUser(userId).then(data => {
      setUser(data);
      setLoading(false);
    });
  }, [userId]); // re-runs when userId changes

  if (loading) return <ActivityIndicator />;
  return <Text>{user?.name}</Text>;
}
```

Effect runs after render, re-runs when dependencies change, cleanup on unmount via return function.

## 4. Jetpack Compose Mental Model

```kotlin
@Composable
fun UserProfile(userId: String) {
    var user by remember { mutableStateOf<User?>(null) }
    var loading by remember { mutableStateOf(true) }

    LaunchedEffect(userId) {
        loading = true
        user = fetchUser(userId) // suspend function
        loading = false
    }

    if (loading) CircularProgressIndicator()
    else Text(user?.name ?: "")
}
```

`LaunchedEffect(key)` runs a coroutine when entering composition or when `key` changes. Automatically cancelled when leaving composition.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Side effect hook | `useEffect(fn, [deps])` | `LaunchedEffect(key) { }` |
| Runs after render | Yes | Yes (after composition) |
| Re-run trigger | Dependency array change | Key parameter change |
| Cleanup | `return () => cleanup()` | Coroutine cancellation / `awaitCancellation()` |
| Async support | `.then()` / `async` in effect | Native `suspend` functions |
| Multiple effects | Multiple `useEffect` calls | Multiple `LaunchedEffect` calls |
| Runs on main thread | Yes | Yes (Main dispatcher by default) |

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
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Button
import androidx.compose.material3.CircularProgressIndicator
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme
import kotlinx.coroutines.delay

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    LaunchedEffectDemo(
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

// Simulates an API call
private suspend fun fetchGreeting(userId: Int): String {
    delay(1500) // simulate network delay
    return when (userId) {
        1 -> "Hello from User 1!"
        2 -> "Greetings from User 2!"
        else -> "Welcome, User $userId!"
    }
}

@Composable
fun LaunchedEffectDemo(modifier: Modifier = Modifier) {
    var userId by remember { mutableIntStateOf(1) }
    var greeting by remember { mutableStateOf<String?>(null) }
    var isLoading by remember { mutableStateOf(false) }

    // LaunchedEffect re-runs when userId changes — like useEffect([userId])
    LaunchedEffect(userId) {
        isLoading = true
        greeting = null
        greeting = fetchGreeting(userId)
        isLoading = false
    }

    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp, Alignment.CenterVertically),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(
            text = "LaunchedEffect vs useEffect",
            style = MaterialTheme.typography.headlineSmall
        )
        Text(
            text = "Fetching greeting for User $userId...",
            style = MaterialTheme.typography.bodyMedium
        )

        when {
            isLoading -> CircularProgressIndicator()
            greeting != null -> Text(
                text = greeting!!,
                style = MaterialTheme.typography.headlineMedium
            )
        }

        Button(onClick = { userId = if (userId == 1) 2 else 1 }) {
            Text("Switch User (triggers LaunchedEffect)")
        }

        Text(
            text = "LaunchedEffect(userId) re-fetches when userId changes.",
            style = MaterialTheme.typography.bodySmall,
            color = MaterialTheme.colorScheme.onSurfaceVariant
        )
    }
}

@Preview(showBackground = true)
@Composable
private fun LaunchedEffectDemoPreview() {
    RNComposeWorkbookTheme {
        LaunchedEffectDemo()
    }
}
```

## 8. How to Run

1. Replace `MainActivity.kt` with the code above.
2. Fix package and theme import.
3. Run on emulator or device.

## 9. Expected Output

A loading spinner appears for ~1.5 seconds, then displays a greeting for User 1. Tapping "Switch User" triggers another loading period and shows a different greeting for User 2.

## 10. Practice Task

Add a `LaunchedEffect(Unit)` that counts from 3 down to 0 on first load (like a splash countdown) using `delay(1000)` in a loop. Display the countdown number above the greeting.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified code here.
```

### What I Changed

- 

## 12. Screenshot Proof

Screenshot showing either the loading spinner or a loaded greeting message.

Suggested filename: `04-06-launchedeffect-vs-useeffect.png`

## 13. Common Mistakes

- **Using LaunchedEffect for event handlers:** Button clicks should use `onClick`, not LaunchedEffect.
- **Missing key parameter:** `LaunchedEffect(Unit)` runs once; `LaunchedEffect(id)` re-runs on id change.
- **Blocking the main thread:** Use `delay` and suspend functions, never `Thread.sleep`.
- **State updates after leaving composition:** Cancelled coroutines won't crash, but be aware of race conditions with long requests.

## 14. Summary

`LaunchedEffect(key) { }` is Compose's `useEffect` for coroutine-based side effects. It runs after composition, restarts when the key changes, and cancels automatically on disposal. Use it for data fetching, timers, and async work—not for event handling.
