# MVVM for React Native Developers

## 1. Goal

Apply **Model–View–ViewModel** in a Compose app: View = Composables, ViewModel = state + actions, Model = data classes and repository logic.

## 2. Why This Matters for React Native Developers

MVVM is not Android-only—many RN teams use similar separation (presentational components + hooks). Android officially recommends ViewModel with Compose. Learning MVVM here maps directly when you later use patterns like container/presenter components in RN.

## 3. React Native Mental Model

- **View:** `PostsScreen.tsx` (JSX only)
- **ViewModel-like:** `usePosts()` hook exposing `{ posts, loading, error, refetch }`
- **Model:** `Post` type + API functions

## 4. Jetpack Compose Mental Model

- **View:** `PostsScreen` composable
- **ViewModel:** `PostsViewModel` with `StateFlow<UiState<List<Post>>>`
- **Model:** `Post` data class + `PostsRepository`

## 5. React Native vs Jetpack Compose Comparison

| MVVM part | RN mapping | Compose mapping |
|-----------|------------|-----------------|
| View | Screen component | `@Composable` |
| ViewModel | Custom hook | `ViewModel` class |
| Model | Types + services | `data class` + repository |
| Bind state | Hook return values | `collectAsState()` |
| User action | `onPress={() => refetch()}` | `onClick = { viewModel.refresh() }` |

## 6. Code Practice Setup

1. Dependencies: `lifecycle-viewmodel-compose`, coroutines, Retrofit stack from section 09.
2. Ensure `PostsViewModel` does not import Compose UI APIs.
3. Screen only observes state and forwards events.

## 7. Copy-Paste Working Code

**`PostsViewModel.kt`** (MVVM-friendly):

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

    init { onEvent(PostsEvent.Load) }

    fun onEvent(event: PostsEvent) {
        when (event) {
            PostsEvent.Load, PostsEvent.Retry -> loadPosts()
        }
    }

    private fun loadPosts() {
        viewModelScope.launch {
            _uiState.value = UiState.Loading
            runCatching { repository.getPosts().take(6) }
                .onSuccess { _uiState.value = UiState.Success(it) }
                .onFailure { _uiState.value = UiState.Error(it.message ?: "Error") }
        }
    }
}

sealed class PostsEvent {
    data object Load : PostsEvent()
    data object Retry : PostsEvent()
}
```

**`PostsScreen.kt`** — thin View:

```kotlin
@Composable
fun PostsScreen(viewModel: PostsViewModel = viewModel()) {
    val uiState by viewModel.uiState.collectAsState()

    Column(Modifier.padding(16.dp)) {
        Text("MVVM Demo")
        Button(onClick = { viewModel.onEvent(PostsEvent.Retry) }) { Text("Retry") }
        when (val s = uiState) {
            is UiState.Loading -> CircularProgressIndicator()
            is UiState.Success -> LazyColumn {
                items(s.data, key = { it.id }) { Text(it.title) }
            }
            is UiState.Error -> Text(s.message)
        }
    }
}
```

## 8. How to Run

Run app; list loads via ViewModel `init`. Tap **Retry** to reload without composable knowing about Retrofit.

## 9. Expected Output

Six post titles after brief loading; retry works identically.

## 10. Practice Task

1. Rename hook-equivalent methods: document which `usePosts` field maps to each `StateFlow`.
2. Add `PostsEvent.SelectPost(id)` and hold `selectedPostId` in ViewModel state.
3. Write unit test skeleton for ViewModel with fake repository (optional).

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot posts list with MVVM file structure in Project panel.

Save as: `screenshots/10-architecture/02-mvvm.png`

## 13. Common Mistakes

- **Fat composable** — business logic in UI instead of ViewModel.
- **ViewModel holding AndroidView/Context** — pass application context via DI only when needed.
- **Mutable state exposed directly** — expose `StateFlow`, mutate privately.
- **Treating repository as ViewModel** — separate responsibilities.

## 14. Summary

MVVM in Compose: Composables are Views, ViewModels survive rotation and hold `StateFlow`, repositories/models handle data. If you know custom hooks in RN, ViewModels will feel familiar—just more structured and lifecycle-aware.
