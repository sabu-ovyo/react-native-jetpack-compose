# Loading, Success, Error UI State

## 1. Goal

Model network UI as explicit **Loading**, **Success**, and **Error** states using a sealed class—equivalent to discriminated unions and `isLoading`/`error` flags in React Native.

## 2. Why This Matters for React Native Developers

RN apps often use multiple `useState` hooks (`loading`, `data`, `error`). Kotlin sealed classes combine those into one exhaustive type, so Compose `when` blocks force you to handle every state—similar to TypeScript union types with `switch`.

## 3. React Native Mental Model

```javascript
const [loading, setLoading] = useState(true);
const [data, setData] = useState(null);
const [error, setError] = useState(null);

if (loading) return <ActivityIndicator />;
if (error) return <Text>{error}</Text>;
return <FlatList data={data} ... />;
```

## 4. Jetpack Compose Mental Model

```kotlin
sealed class UiState<out T> {
    data object Loading : UiState<Nothing>()
    data class Success<T>(val data: T) : UiState<T>()
    data class Error(val message: String) : UiState<Nothing>()
}

when (val state = uiState) {
    is UiState.Loading -> CircularProgressIndicator()
    is UiState.Success -> PostList(state.data)
    is UiState.Error -> Text(state.message)
}
```

## 5. React Native vs Jetpack Compose Comparison

| Approach | React Native | Compose + Kotlin |
|----------|--------------|------------------|
| Multiple booleans | Common, easy to desync | Avoid for network UI |
| Union / sealed type | TS union + checks | `sealed class` + exhaustive `when` |
| Empty state | Extra `data.length === 0` | Add `Empty` variant or check in `Success` |
| Retry | Button calls loader again | `viewModel.refresh()` |
| State holder | `useState` | `StateFlow` / `mutableStateOf` |

## 6. Code Practice Setup

1. Use `PostsRepository` from lesson 07.
2. Create generic `UiState` in `com.example.rncomposeworkbook.ui.common`.
3. Build a polished `PostsScreen` with loading, error, and success layouts.

## 7. Copy-Paste Working Code

**`app/src/main/java/com/example/rncomposeworkbook/ui/common/UiState.kt`**

```kotlin
package com.example.rncomposeworkbook.ui.common

sealed class UiState<out T> {
    data object Loading : UiState<Nothing>()
    data class Success<T>(val data: T) : UiState<T>()
    data class Error(val message: String) : UiState<Nothing>()
}
```

**`app/src/main/java/com/example/rncomposeworkbook/ui/posts/PostsViewModel.kt`**

```kotlin
package com.example.rncomposeworkbook.ui.posts

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.example.rncomposeworkbook.data.model.Post
import com.example.rncomposeworkbook.data.repository.PostsRepositoryImpl
import com.example.rncomposeworkbook.ui.common.UiState
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.launch

class PostsViewModel(
    private val repository: PostsRepositoryImpl = PostsRepositoryImpl()
) : ViewModel() {

    private val _uiState = MutableStateFlow<UiState<List<Post>>>(UiState.Loading)
    val uiState: StateFlow<UiState<List<Post>>> = _uiState.asStateFlow()

    init { refresh() }

    fun refresh() {
        viewModelScope.launch {
            _uiState.value = UiState.Loading
            runCatching {
                repository.getPosts().take(10)
            }.onSuccess { posts ->
                _uiState.value = UiState.Success(posts)
            }.onFailure { e ->
                _uiState.value = UiState.Error(e.message ?: "Something went wrong")
            }
        }
    }
}
```

**`app/src/main/java/com/example/rncomposeworkbook/ui/posts/PostsScreen.kt`**

```kotlin
package com.example.rncomposeworkbook.ui.posts

import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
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
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.lifecycle.viewmodel.compose.viewModel
import com.example.rncomposeworkbook.ui.common.UiState

@Composable
fun PostsScreen(viewModel: PostsViewModel = viewModel()) {
    val uiState by viewModel.uiState.collectAsState()

    Column(Modifier.fillMaxSize().padding(16.dp)) {
        Text("Loading / Success / Error", style = MaterialTheme.typography.titleLarge)

        when (val state = uiState) {
            is UiState.Loading -> {
                Box(Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
                    CircularProgressIndicator()
                }
            }
            is UiState.Success -> {
                if (state.data.isEmpty()) {
                    Text("No posts found.")
                } else {
                    LazyColumn(verticalArrangement = Arrangement.spacedBy(8.dp)) {
                        items(state.data, key = { it.id }) { post ->
                            Text("${post.id}. ${post.title}")
                        }
                    }
                }
            }
            is UiState.Error -> {
                Column(verticalArrangement = Arrangement.spacedBy(8.dp)) {
                    Text("Error: ${state.message}", color = MaterialTheme.colorScheme.error)
                    Button(onClick = { viewModel.refresh() }) {
                        Text("Try Again")
                    }
                }
            }
        }
    }
}
```

**`MainActivity.kt`:**

```kotlin
setContent {
    MaterialTheme {
        PostsScreen()
    }
}
```

## 8. How to Run

1. Run with network enabled—see loading then list.
2. Enable airplane mode, tap **Try Again**—see error UI.
3. Disable airplane mode, retry—return to success.

## 9. Expected Output

| Phase | Screen |
|-------|--------|
| Loading | Centered `CircularProgressIndicator` |
| Success | Numbered post titles |
| Error | Red error text + **Try Again** button |

## 10. Practice Task

1. Add `UiState.Empty` or handle empty list inside `Success`.
2. Show a skeleton placeholder instead of spinner during loading.
3. Mirror your RN habit: sketch the same three states in a comment as separate `useState` hooks, then explain why sealed class is cleaner.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Capture two screenshots: success state and error state with **Try Again**.

Save as: `screenshots/09-networking/08-ui-state-success-error.png`

## 13. Common Mistakes

- **Forgetting loading when retrying** — set `Loading` at start of every refresh.
- **Showing stale success data while reloading** — decide UX: keep list visible or clear to loading.
- **Non-exhaustive `when`** — add `else` branch or seal all types.
- **Storing error as nullable string alongside data** — duplicates RN boolean soup anti-pattern.

## 14. Summary

Treat network screens as state machines: Loading, Success, Error. Sealed classes encode that machine in one type—like TypeScript unions—and Compose `when` renders each case. This pattern is the foundation for list screens, forms, and architecture lessons ahead.
