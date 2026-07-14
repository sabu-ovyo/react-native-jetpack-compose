# UI State Sealed Class

## 1. Goal

Model screen state with a feature-specific sealed class hierarchy (Loading, Success, Error, Empty)—building on generic `UiState<T>` from networking lessons with richer, typed success data.

## 2. Why This Matters for React Native Developers

TypeScript discriminated unions (`type State = { status: 'loading' } | { status: 'success', data: T }`) catch missing cases at compile time. Kotlin sealed classes do the same for Compose `when`—better than parallel boolean flags.

## 3. React Native Mental Model

```typescript
type PostsState =
  | { kind: 'loading' }
  | { kind: 'empty' }
  | { kind: 'success'; posts: Post[] }
  | { kind: 'error'; message: string };
```

## 4. Jetpack Compose Mental Model

```kotlin
sealed interface PostsScreenState {
    data object Loading : PostsScreenState
    data object Empty : PostsScreenState
    data class Success(val posts: List<Post>, val lastUpdated: Long) : PostsScreenState
    data class Error(val message: String, val canRetry: Boolean) : PostsScreenState
}
```

## 5. React Native vs Jetpack Compose Comparison

| Pattern | RN + TS | Kotlin + Compose |
|---------|---------|------------------|
| Union type | `type` / `interface` variants | `sealed class` / `sealed interface` |
| Exhaustive switch | `switch(state.kind)` | `when (state) { ... }` |
| Narrowing | Type guards | Smart casts after `when` |
| Generic wrapper | Optional | `UiState<T>` or feature-specific |

## 6. Code Practice Setup

1. Replace `UiState<List<Post>>` with `PostsScreenState` in posts feature.
2. Include metadata in `Success` (timestamp).

## 7. Copy-Paste Working Code

**`app/src/main/java/com/example/rncomposeworkbook/ui/posts/PostsScreenState.kt`**

```kotlin
package com.example.rncomposeworkbook.ui.posts

import com.example.rncomposeworkbook.data.model.Post

sealed interface PostsScreenState {
    data object Loading : PostsScreenState
    data object Empty : PostsScreenState
    data class Success(
        val posts: List<Post>,
        val lastUpdatedEpochMs: Long
    ) : PostsScreenState
    data class Error(val message: String, val canRetry: Boolean = true) : PostsScreenState
}
```

**`PostsViewModel.kt`:**

```kotlin
private val _state = MutableStateFlow<PostsScreenState>(PostsScreenState.Loading)
val state: StateFlow<PostsScreenState> = _state.asStateFlow()

fun refresh() {
    viewModelScope.launch {
        _state.value = PostsScreenState.Loading
        runCatching { repository.getPosts() }
            .onSuccess { posts ->
                _state.value = when {
                    posts.isEmpty() -> PostsScreenState.Empty
                    else -> PostsScreenState.Success(posts.take(12), System.currentTimeMillis())
                }
            }
            .onFailure { e ->
                _state.value = PostsScreenState.Error(e.message ?: "Error")
            }
    }
}
```

**`PostsScreen.kt`:**

```kotlin
when (val state = uiState) {
    PostsScreenState.Loading -> CircularProgressIndicator()
    PostsScreenState.Empty -> Text("No posts yet.")
    is PostsScreenState.Success -> {
        Text("Updated: ${state.lastUpdatedEpochMs}")
        LazyColumn {
            items(state.posts, key = { it.id }) { PostRow(it) }
        }
    }
    is PostsScreenState.Error -> {
        Text(state.message)
        if (state.canRetry) Button(onClick = { viewModel.refresh() }) { Text("Retry") }
    }
}
```

## 8. How to Run

Load posts—see success with timestamp. Use fake empty repository temporarily to trigger `Empty`.

## 9. Expected Output

Success state shows list + epoch ms; empty and error branches render dedicated UI.

## 10. Practice Task

1. Add `Refreshing` variant for pull-to-refresh while keeping old data visible.
2. Map RN TypeScript union in comments next to sealed class.
3. Use `sealed interface` vs `sealed class`—note `data object` for singleton states.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot success state with timestamp visible.

Save as: `screenshots/10-architecture/07-ui-state-sealed-class.png`

## 13. Common Mistakes

- **Boolean `isLoading` + nullable `data`** — desync risk; prefer sealed types.
- **Default `else` branch hiding new states** — exhaustive `when` catches new variants at compile time.
- **Putting sealed class in ViewModel file** — feature package `PostsScreenState.kt` is clearer.
- **Success with null data** — use `Empty` state instead.

## 14. Summary

Feature-specific sealed classes are Kotlin’s answer to TS discriminated unions—one type, exhaustive handling, smart casts in `when`. They make loading/success/error/empty UI explicit and compiler-checked, which scales better than multiple `useState` hooks.
