# Screen State / Event Pattern

## 1. Goal

Implement the **state + event** pattern: UI sends `PostsEvent` to ViewModel; ViewModel updates `PostsScreenState`—the Compose equivalent of dispatching actions to a reducer or calling hook methods.

## 2. Why This Matters for React Native Developers

Patterns like Redux (`dispatch(loadPosts())`) or explicit hook APIs (`refetch()`, `selectItem(id)`) avoid scattering callbacks. Sealed `Event` types + sealed `State` types give compile-time safety similar to Redux Toolkit action unions.

## 3. React Native Mental Model

```javascript
function reducer(state, action) {
  switch (action.type) {
    case 'LOAD': return { ...state, loading: true };
    case 'SUCCESS': return { loading: false, data: action.payload };
  }
}
```

Or hook methods: `const { load, select } = usePosts()`.

## 4. Jetpack Compose Mental Model

```kotlin
sealed interface PostsEvent {
    data object Load : PostsEvent
    data object Retry : PostsEvent
    data class SelectPost(val id: Int) : PostsEvent
}

fun onEvent(event: PostsEvent) {
    when (event) { ... }
}
```

Single entry point `onEvent` keeps ViewModel API small.

## 5. React Native vs Jetpack Compose Comparison

| Pattern | RN | Compose ViewModel |
|---------|-----|-------------------|
| Action | `{ type: 'LOAD' }` | `PostsEvent.Load` |
| State | `useReducer` state | `StateFlow<PostsScreenState>` |
| Dispatch | `dispatch(action)` | `viewModel.onEvent(event)` |
| UI callback | `onPress={() => load()}` | `onClick = { onEvent(Load) }` |

## 6. Code Practice Setup

1. Define `PostsEvent` and `PostsScreenState` in `feature/posts/`.
2. Refactor ViewModel to single `onEvent` function.
3. Pass `onEvent` lambda to child composables instead of many callbacks.

## 7. Copy-Paste Working Code

**`PostsEvent.kt`:**

```kotlin
package com.example.rncomposeworkbook.feature.posts

sealed interface PostsEvent {
    data object Load : PostsEvent
    data object Retry : PostsEvent
    data class SelectPost(val id: Int) : PostsEvent
}
```

**`PostsViewModel.kt`:**

```kotlin
package com.example.rncomposeworkbook.feature.posts

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.example.rncomposeworkbook.data.repository.PostsRepositoryImpl
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.launch

class PostsViewModel(
    private val repository: PostsRepositoryImpl = PostsRepositoryImpl()
) : ViewModel() {

    private val _state = MutableStateFlow<PostsScreenState>(PostsScreenState.Loading)
    val state: StateFlow<PostsScreenState> = _state.asStateFlow()

    private val _selectedId = MutableStateFlow<Int?>(null)
    val selectedId: StateFlow<Int?> = _selectedId.asStateFlow()

    init { onEvent(PostsEvent.Load) }

    fun onEvent(event: PostsEvent) {
        when (event) {
            PostsEvent.Load, PostsEvent.Retry -> loadPosts()
            is PostsEvent.SelectPost -> _selectedId.value = event.id
        }
    }

    private fun loadPosts() {
        viewModelScope.launch {
            _state.value = PostsScreenState.Loading
            runCatching { repository.getPosts().take(10) }
                .onSuccess { posts ->
                    _state.value = if (posts.isEmpty()) PostsScreenState.Empty
                    else PostsScreenState.Success(posts, System.currentTimeMillis())
                }
                .onFailure { _state.value = PostsScreenState.Error(it.message ?: "Error") }
        }
    }
}
```

**`PostsScreen.kt`:**

```kotlin
@Composable
fun PostsScreen(
    viewModel: PostsViewModel = viewModel(),
    onEvent: (PostsEvent) -> Unit = viewModel::onEvent
) {
    val state by viewModel.state.collectAsState()
    val selectedId by viewModel.selectedId.collectAsState()

    Column(Modifier.padding(16.dp)) {
        Text("State / Event Pattern")
        selectedId?.let { Text("Selected post id: $it") }

        when (val s = state) {
            PostsScreenState.Loading -> CircularProgressIndicator()
            PostsScreenState.Empty -> Text("Empty")
            is PostsScreenState.Success -> LazyColumn {
                items(s.posts, key = { it.id }) { post ->
                    Button(onClick = { onEvent(PostsEvent.SelectPost(post.id)) }) {
                        Text(post.title, maxLines = 1)
                    }
                }
            }
            is PostsScreenState.Error -> {
                Text(s.message)
                Button(onClick = { onEvent(PostsEvent.Retry) }) { Text("Retry") }
            }
        }
    }
}
```

## 8. How to Run

Tap post buttons to select; tap **Retry** after toggling airplane mode. All actions flow through `onEvent`.

## 9. Expected Output

Selected id updates at top; list reloads on retry; loading spinner on refresh.

## 10. Practice Task

1. Add `PostsEvent.ClearSelection`.
2. Log each event to Logcat in `onEvent` for debugging.
3. Compare to `useReducer` in a comment block in practice area.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot with selected post id visible + list on screen.

Save as: `screenshots/10-architecture/12-state-event-pattern.png`

## 13. Common Mistakes

- **Many public ViewModel methods** — `load()`, `retry()`, `select()` — prefer `onEvent` when events grow.
- **Events that mutate state from UI directly** — UI sends events; ViewModel owns state.
- **Giant event sealed class for whole app** — scope per feature screen.
- **Forgetting to handle new event** — exhaustive `when` on sealed `PostsEvent`.

## 14. Summary

State/event pattern: sealed `State` for what UI renders, sealed `Event` for user/system actions, one `onEvent` entry in ViewModel. Maps cleanly from Redux reducers or explicit hook APIs—keeps Compose screens declarative and ViewModels testable.
