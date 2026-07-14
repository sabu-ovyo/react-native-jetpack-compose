# Repository Pattern

## 1. Goal

Introduce a repository layer between Retrofit and your UI—the same separation you achieve with `services/postsApi.ts` in React Native—so ViewModels do not call HTTP clients directly.

## 2. Why This Matters for React Native Developers

Mature RN apps rarely call `fetch` inside components. They use a service or repository module. Android MVVM expects the same: `ViewModel → Repository → ApiService`. This makes caching, error mapping, and offline swaps possible without rewriting UI.

## 3. React Native Mental Model

```javascript
// services/postRepository.js
export async function fetchPosts() {
  const { data } = await api.get('/posts');
  return data;
}

// In hook
const posts = await fetchPosts();
```

## 4. Jetpack Compose Mental Model

```kotlin
class PostsRepository(private val api: PostsApiService) {
    suspend fun getPosts(): List<Post> = api.getPosts()
}

class PostsViewModel(private val repository: PostsRepository) : ViewModel() {
    // calls repository.getPosts()
}
```

The repository is the single front door for post data.

## 5. React Native vs Jetpack Compose Comparison

| Layer | React Native | Android |
|-------|--------------|---------|
| HTTP client | Axios instance | Retrofit `PostsApiService` |
| Abstraction | `repository.ts` / hooks | `PostsRepository` class |
| UI consumer | `useEffect` + `useState` | `ViewModel` + `StateFlow` |
| Swapping data source | Mock repository in Jest | Fake repository implementing same interface |
| Caching | React Query / manual | Room / DataStore behind repository |

## 6. Code Practice Setup

1. Keep models and `RetrofitClient` from earlier lessons.
2. Create `com.example.rncomposeworkbook.data.repository`.
3. Inject repository into `PostsViewModel` manually (Hilt comes in architecture section).

## 7. Copy-Paste Working Code

**`app/src/main/java/com/example/rncomposeworkbook/data/repository/PostsRepository.kt`**

```kotlin
package com.example.rncomposeworkbook.data.repository

import com.example.rncomposeworkbook.data.model.Post
import com.example.rncomposeworkbook.data.remote.PostsApiService
import com.example.rncomposeworkbook.data.remote.RetrofitClient

interface PostsRepository {
    suspend fun getPosts(): List<Post>
    suspend fun getPost(id: Int): Post
}

class PostsRepositoryImpl(
    private val api: PostsApiService = RetrofitClient.postsApi
) : PostsRepository {
    override suspend fun getPosts(): List<Post> {
        return api.getPosts()
    }

    override suspend fun getPost(id: Int): Post {
        return api.getPost(id)
    }
}
```

**`app/src/main/java/com/example/rncomposeworkbook/ui/posts/PostsViewModel.kt`** — updated:

```kotlin
package com.example.rncomposeworkbook.ui.posts

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.example.rncomposeworkbook.data.model.Post
import com.example.rncomposeworkbook.data.repository.PostsRepositoryImpl
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.launch

sealed class PostsUiState {
    data object Loading : PostsUiState()
    data class Success(val posts: List<Post>) : PostsUiState()
    data class Error(val message: String) : PostsUiState()
}

class PostsViewModel(
    private val repository: PostsRepositoryImpl = PostsRepositoryImpl()
) : ViewModel() {

    private val _uiState = MutableStateFlow<PostsUiState>(PostsUiState.Loading)
    val uiState: StateFlow<PostsUiState> = _uiState.asStateFlow()

    init {
        refresh()
    }

    fun refresh() {
        viewModelScope.launch {
            _uiState.value = PostsUiState.Loading
            runCatching {
                repository.getPosts().take(8)
            }.onSuccess { posts ->
                _uiState.value = PostsUiState.Success(posts)
            }.onFailure { error ->
                _uiState.value = PostsUiState.Error(error.message ?: "Unknown error")
            }
        }
    }
}
```

**`MainActivity.kt`** — use same `PostsScreen` from lesson 06.

## 8. How to Run

1. Run the app.
2. Confirm posts still load—now through repository, not direct Retrofit in ViewModel.
3. Add a log line inside `PostsRepositoryImpl.getPosts()` and verify it appears in Logcat.

## 9. Expected Output

Eight post titles displayed; Logcat shows repository log before network response.

## 10. Practice Task

1. Add `FakePostsRepository` returning hard-coded posts for offline demo; swap it in ViewModel.
2. Map HTTP exceptions to user-friendly messages inside the repository.
3. Add `getPostsForUser(userId: Int)` using the query endpoint from lesson 05.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot app list + Logcat line from repository layer.

Save as: `screenshots/09-networking/07-repository-pattern.png`

## 13. Common Mistakes

- **Repository calling Composables** — repositories are pure Kotlin, no UI imports.
- **ViewModel creating Retrofit directly** — bypasses testability and future caching.
- **God repository** — one mega-class for every API; split by feature (`PostsRepository`, `UsersRepository`).
- **Returning Retrofit `Response<T>` to UI** — map to domain/result types in repository.

## 14. Summary

The repository pattern mirrors RN service modules: UI layers ask for data, repositories decide how to fetch it. ViewModels stay small, Retrofit stays isolated, and you can plug in fakes or Room later without touching Compose screens.
