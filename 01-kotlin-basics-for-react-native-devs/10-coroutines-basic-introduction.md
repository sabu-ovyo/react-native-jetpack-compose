# Coroutines: Basic Introduction

## 1. Goal

Understand Kotlin coroutines at a beginner level—`suspend`, `CoroutineScope`, `launch`, and `delay`—as the counterpart to `async/await` and `setTimeout` patterns in React Native, without building a full networking stack yet.

## 2. Why This Matters for React Native Developers

RN fetches with `async/await`; Compose apps use **suspend functions** on background dispatchers so the UI thread stays smooth. You will see `viewModelScope.launch { }` and `LaunchedEffect { }` in later modules. This lesson introduces the vocabulary so those APIs are not magic.

## 3. React Native Mental Model

```typescript
async function loadGreeting(): Promise<string> {
  await new Promise((r) => setTimeout(r, 1000));
  return "Hello from async";
}

useEffect(() => {
  let cancelled = false;
  loadGreeting().then((text) => {
    if (!cancelled) setMessage(text);
  });
  return () => { cancelled = true; };
}, []);
```

JS single-threaded event loop + Promises; `await` suspends async function.

## 4. Jetpack Compose Mental Model

```kotlin
suspend fun loadGreeting(): String {
    delay(1000)
    return "Hello from coroutine"
}

// In composable (main-safe pattern for effects):
LaunchedEffect(Unit) {
    val text = loadGreeting()
    message = text
}

// Or manual scope (learning only — prefer LaunchedEffect in UI):
scope.launch {
    val text = loadGreeting()
    message = text
}
```

`suspend` = function that can pause without blocking the thread; coroutine machinery resumes later.

## 5. React Native vs Jetpack Compose Comparison

| Idea | React Native | Kotlin coroutines |
|------|--------------|-------------------|
| Async syntax | `async/await` | `suspend` + `await` APIs |
| Delay | `setTimeout` | `delay(ms)` |
| Fire-and-forget | floating Promise | `launch { }` |
| Structured cleanup | `useEffect` return | `LaunchedEffect` / job cancel |
| Thread | JS thread + native modules | Main + `Dispatchers.IO` |
| Error handling | try/catch async | try/catch in coroutine |
| UI update | `setState` on resolve | update Compose state on main |

## 6. Code Practice Setup

Workbook project; uses `rememberCoroutineScope`, `LaunchedEffect`, Material 3.

No extra Gradle deps—`kotlinx-coroutines` ships with Compose BOM.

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
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.rememberCoroutineScope
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RnComposeWorkbookTheme
import kotlinx.coroutines.delay
import kotlinx.coroutines.launch

sealed class LoadState {
    data object Idle : LoadState()
    data object Loading : LoadState()
    data class Done(val message: String) : LoadState()
}

suspend fun loadGreeting(): String {
    delay(1200)
    return "Hello from coroutine (like async/await)"
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RnComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    CoroutinesIntroScreen(Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
private fun CoroutinesIntroScreen(modifier: Modifier = Modifier) {
    var state by remember { mutableStateOf<LoadState>(LoadState.Idle) }
    val scope = rememberCoroutineScope()

    fun load() {
        scope.launch {
            state = LoadState.Loading
            val msg = loadGreeting()
            state = LoadState.Done(msg)
        }
    }

    LaunchedEffect(Unit) {
        // Auto-load once on first composition (like useEffect)
        load()
    }

    Column(
        modifier = modifier.padding(24.dp).fillMaxSize(),
        verticalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        Text("Coroutines Intro", style = MaterialTheme.typography.headlineMedium)
        when (state) {
            LoadState.Idle -> Text("Idle")
            LoadState.Loading -> CircularProgressIndicator()
            is LoadState.Done -> Text(state.message)
        }
        Button(onClick = { load() }) { Text("Reload (launch)") }
    }
}
```

## 8. How to Run

Run ▶; spinner ~1.2s then greeting; Reload repeats.

## 9. Expected Output

- Brief loading indicator on start
- Message containing "Hello from coroutine"
- Reload triggers spinner again then text

## 10. Practice Task

1. Change delay to 2000 ms; observe UX difference.
2. Add `LoadState.Error` sealed branch with try/catch around `loadGreeting()` (throw if message empty after trim—simulate).
3. Comment in Section 11 which RN hook this felt like (`useEffect` vs manual button).
4. Screenshot **Done** state; paste code.

## 11. Practice Area

### My Practiced Code

```kotlin


```

### What I Changed

- 
- 
- 

## 12. Screenshot Proof

**Filename:** `01-kotlin-basics-for-react-native-devs-10-coroutines-basic-introduction.png`

## 13. Common Mistakes

- **Calling `suspend` from non-suspend without coroutine** — compile error; use `launch` / `LaunchedEffect`.
- **Blocking main thread with `Thread.sleep`** — use `delay`.
- **GlobalScope in UI** — prefer `rememberCoroutineScope` / `LaunchedEffect`.
- **Forgetting state updates run on main** — `launch` from scope defaults to Main in Compose context.
- **Treating coroutine as OS thread** — lighter structured concurrency; many coroutines on few threads.

## 14. Summary

Coroutines + `suspend` are Kotlin’s async story—`delay` and `launch` mirror `setTimeout` and Promise chains; `LaunchedEffect` mirrors `useEffect` for one-shot loads. Full networking comes later; you now have the async vocabulary for Compose architecture lessons.
