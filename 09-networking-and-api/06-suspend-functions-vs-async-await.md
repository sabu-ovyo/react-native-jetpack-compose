# Suspend Functions vs async / await

## 1. Goal

Call Retrofit `suspend` functions from coroutines—the Kotlin equivalent of `async/await`—without blocking the Android main thread.

## 2. Why This Matters for React Native Developers

JavaScript `async/await` looks sequential but runs on the event loop. Kotlin `suspend` functions pause coroutines, not threads, letting you write linear network code that still respects Android’s main-thread UI rules. Confusing `Thread.sleep` with `delay`, or calling blocking code on the main thread, causes ANRs (App Not Responding).

## 3. React Native Mental Model

```javascript
async function loadPosts() {
  setLoading(true);
  try {
    const data = await api.get('/posts');
    setPosts(data);
  } catch (e) {
    setError(e.message);
  } finally {
    setLoading(false);
  }
}
```

## 4. Jetpack Compose Mental Model

```kotlin
viewModelScope.launch {
    _uiState.value = UiState.Loading
    try {
        val posts = repository.getPosts()
        _uiState.value = UiState.Success(posts)
    } catch (e: Exception) {
        _uiState.value = UiState.Error(e.message ?: "Unknown error")
    }
}
```

Retrofit `suspend` functions suspend the coroutine until the HTTP response returns.

## 5. React Native vs Jetpack Compose Comparison

| Concept | JS async/await | Kotlin coroutines |
|---------|--------------|-------------------|
| Mark async | `async function` | `suspend fun` |
| Start work | Call function | `launch` / `async` coroutine builder |
| Pause | `await` promise | Suspend at `suspend` call |
| Scope | Implicit event loop | `viewModelScope`, `lifecycleScope`, `rememberCoroutineScope` |
| Cancellation | `AbortController` | `Job.cancel()` / structured concurrency |
| UI thread | Single JS thread for RN | Android main thread must stay free |

## 6. Code Practice Setup

1. Keep Retrofit service from prior lessons.
2. Add ViewModel dependency: `implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.8.7")`.
3. Create `PostsViewModel` using `viewModelScope.launch`.

## 7. Copy-Paste Working Code

**`app/src/main/java/com/example/rncomposeworkbook/ui/posts/PostsViewModel.kt`**

```kotlin
package com.example.rncomposeworkbook.ui.posts

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.example.rncomposeworkbook.data.model.Post
import com.example.rncomposeworkbook.data.remote.RetrofitClient
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.launch

sealed class PostsUiState {
    data object Loading : PostsUiState()
    data class Success(val posts: List<Post>) : PostsUiState()
    data class Error(val message: String) : PostsUiState()
}

class PostsViewModel : ViewModel() {
    private val _uiState = MutableStateFlow<PostsUiState>(PostsUiState.Loading)
    val uiState: StateFlow<PostsUiState> = _uiState.asStateFlow()

    init {
        loadPosts()
    }

    fun loadPosts() {
        viewModelScope.launch {
            _uiState.value = PostsUiState.Loading
            try {
                delay(500) // simulate slow network — like await setTimeout demo
                val posts = RetrofitClient.postsApi.getPosts().take(5)
                _uiState.value = PostsUiState.Success(posts)
            } catch (e: Exception) {
                _uiState.value = PostsUiState.Error(e.message ?: "Failed to load")
            }
        }
    }
}
```

**`app/src/main/java/com/example/rncomposeworkbook/MainActivity.kt`**

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.Button
import androidx.compose.material3.CircularProgressIndicator
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.collectAsState
import androidx.compose.runtime.getValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.lifecycle.viewmodel.compose.viewModel
import com.example.rncomposeworkbook.ui.posts.PostsUiState
import com.example.rncomposeworkbook.ui.posts.PostsViewModel

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                PostsScreen()
            }
        }
    }
}

@Composable
fun PostsScreen(viewModel: PostsViewModel = viewModel()) {
    val uiState by viewModel.uiState.collectAsState()

    Column(Modifier.fillMaxSize().padding(16.dp)) {
        Text("Suspend vs async/await Demo")
        Button(onClick = { viewModel.loadPosts() }) { Text("Reload") }

        when (val state = uiState) {
            is PostsUiState.Loading -> CircularProgressIndicator()
            is PostsUiState.Success -> LazyColumn {
                items(state.posts, key = { it.id }) { post ->
                    Text(post.title)
                }
            }
            is PostsUiState.Error -> Text("Error: ${state.message}")
        }
    }
}
```

## 8. How to Run

1. Run the app—posts load automatically in `init`.
2. Tap **Reload** to re-run the suspend network call.
3. Toggle airplane mode and tap **Reload** to see error state.

## 9. Expected Output

- Brief spinner (500ms delay + network time).
- Five post titles in a list.
- Error message if network is unavailable.

## 10. Practice Task

1. Replace `delay(500)` with only the Retrofit call—note faster UI.
2. Add `async` to fetch posts and users in parallel, then combine results in UI.
3. Log `coroutineContext` in the `launch` block to Logcat and compare to RN’s single-thread feel.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot showing success list and/or error state after disabling network.

Save as: `screenshots/09-networking/06-suspend-functions.png`

## 13. Common Mistakes

- **Calling `runBlocking` in composables** — freezes UI; use `LaunchedEffect` or ViewModel scope.
- **Using `GlobalScope`** — leaks work beyond lifecycle; prefer `viewModelScope`.
- **Blocking with `.execute()` on main thread** — use Retrofit `suspend` APIs.
- **Ignoring cancellation** — long loops in coroutines should call `ensureActive()`.

## 14. Summary

`suspend` + coroutines are Kotlin’s `async/await`: sequential-looking code that respects threading rules. In Compose apps, start network work from `viewModelScope.launch` or `LaunchedEffect`, call Retrofit `suspend` functions, and publish results via `StateFlow` or `mutableStateOf`.
