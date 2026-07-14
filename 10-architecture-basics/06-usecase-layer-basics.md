# Use Case Layer Basics

## 1. Goal

Introduce a thin **use case** (interactor) layer between ViewModel and Repository for single business actions—similar to extracting “load posts” or “login user” functions from fat hooks in React Native.

## 2. Why This Matters for React Native Developers

When hooks grow past ~100 lines, teams extract `loginUser()`, `validateForm()`, or `fetchFeedPage()`. Use cases are those functions as classes: one public `suspend operator fun invoke()`. ViewModels orchestrate use cases instead of calling repositories directly for every action.

## 3. React Native Mental Model

```javascript
// useCases/loadPosts.js
export async function loadPosts(api) {
  const posts = await api.getPosts();
  return posts.filter((p) => p.title.length > 10);
}
```

## 4. Jetpack Compose Mental Model

```kotlin
class GetFilteredPostsUseCase(private val repository: PostsRepository) {
    suspend operator fun invoke(): List<Post> {
        return repository.getPosts().filter { it.title.length > 10 }
    }
}
```

ViewModel calls `getFilteredPostsUseCase()`.

## 5. React Native vs Jetpack Compose Comparison

| RN | Use case layer |
|----|----------------|
| Named async function | `class` with `invoke()` |
| Called from hook | Called from ViewModel |
| Business rules | Filtering, validation, combining repos |
| Testing | Unit test function | Unit test use case class |

## 6. Code Practice Setup

1. Create `com.example.rncomposeworkbook.domain.usecase`.
2. Inject `PostsRepository` into use case (manual constructor for now).

## 7. Copy-Paste Working Code

**`app/src/main/java/com/example/rncomposeworkbook/domain/usecase/GetFilteredPostsUseCase.kt`**

```kotlin
package com.example.rncomposeworkbook.domain.usecase

import com.example.rncomposeworkbook.data.model.Post
import com.example.rncomposeworkbook.data.repository.PostsRepository

class GetFilteredPostsUseCase(
    private val repository: PostsRepository
) {
    suspend operator fun invoke(minTitleLength: Int = 10): List<Post> {
        return repository.getPosts()
            .filter { it.title.length >= minTitleLength }
            .take(15)
    }
}
```

**`PostsViewModel.kt`:**

```kotlin
package com.example.rncomposeworkbook.ui.posts

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.example.rncomposeworkbook.data.repository.PostsRepositoryImpl
import com.example.rncomposeworkbook.domain.usecase.GetFilteredPostsUseCase
import com.example.rncomposeworkbook.ui.common.UiState
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.launch

class PostsViewModel : ViewModel() {
    private val getFilteredPosts = GetFilteredPostsUseCase(PostsRepositoryImpl())

    private val _uiState = MutableStateFlow<UiState<List<com.example.rncomposeworkbook.data.model.Post>>>(UiState.Loading)
    val uiState: StateFlow<UiState<List<com.example.rncomposeworkbook.data.model.Post>>> = _uiState.asStateFlow()

    init { refresh() }

    fun refresh() {
        viewModelScope.launch {
            _uiState.value = UiState.Loading
            runCatching { getFilteredPosts(minTitleLength = 20) }
                .onSuccess { _uiState.value = UiState.Success(it) }
                .onFailure { _uiState.value = UiState.Error(it.message ?: "Error") }
        }
    }
}
```

## 8. How to Run

Run posts screen; only posts with titles ≥ 20 characters appear (filtered subset).

## 9. Expected Output

Shorter list than full 100 posts—all displayed titles are relatively long strings.

## 10. Practice Task

1. Add `GetPostByIdUseCase` wrapping repository `getPost`.
2. Add validation use case for create-post form (non-blank fields).
3. Decide which rules stay in use case vs ViewModel—document one-line rule of thumb.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot filtered list with count in TopAppBar subtitle.

Save as: `screenshots/10-architecture/06-usecase-layer.png`

## 13. Common Mistakes

- **Use case that only delegates** — `invoke() = repository.getPosts()` adds no value yet.
- **Use case calling Composables** — domain layer stays UI-free.
- **Too many micro use cases** — one per trivial line clutters project.
- **ViewModel still huge** — move more rules into use cases when ViewModel grows.

## 14. Summary

Use cases encapsulate one business action between ViewModel and Repository—like named functions extracted from bloated RN hooks. Use them when you have filtering, validation, or multi-repository coordination; skip when a repository call alone is enough.
