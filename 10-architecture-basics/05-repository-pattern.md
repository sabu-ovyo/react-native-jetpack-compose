# Repository Pattern

## 1. Goal

Revisit the repository as an architecture boundary in MVVM—not just for networking—so ViewModels depend on abstractions you can fake in tests, matching RN service/repository modules.

## 2. Why This Matters for React Native Developers

You may have `getPosts()` in both a hook and `api.ts`. In Android architecture, the **interface** `PostsRepository` is the contract ViewModels depend on. Swapping implementations (API, cache, fake) does not require UI changes—same benefit as mocking Axios in Jest.

## 3. React Native Mental Model

```javascript
// postsRepository.js
export const postsRepository = {
  async list() { return (await api.get('/posts')).data; }
};
```

## 4. Jetpack Compose Mental Model

```kotlin
interface PostsRepository {
    suspend fun getPosts(): List<Post>
}

class PostsRepositoryImpl(private val api: PostsApiService) : PostsRepository { ... }
class FakePostsRepository : PostsRepository { ... }
```

ViewModel constructor: `PostsViewModel(private val repository: PostsRepository)`.

## 5. React Native vs Jetpack Compose Comparison

| Concern | RN | Android |
|---------|-----|---------|
| Contract | Module exports | Kotlin `interface` |
| Fake for tests | jest.mock | `FakePostsRepository` |
| Combine sources | React Query cache | Repository merges API + Room |
| Single entry | `repository.list()` | `repository.getPosts()` |

## 6. Code Practice Setup

1. Refactor `PostsRepository` to interface + impl from section 09.
2. Add `FakePostsRepository` for offline demo toggle in ViewModel.

## 7. Copy-Paste Working Code

**`PostsRepository.kt`:**

```kotlin
package com.example.rncomposeworkbook.data.repository

import com.example.rncomposeworkbook.data.model.Post

interface PostsRepository {
    suspend fun getPosts(): List<Post>
}

class PostsRepositoryImpl(
    private val api: com.example.rncomposeworkbook.data.remote.PostsApiService =
        com.example.rncomposeworkbook.data.remote.NetworkModule.postsApi
) : PostsRepository {
    override suspend fun getPosts(): List<Post> = api.getPosts()
}

class FakePostsRepository : PostsRepository {
    override suspend fun getPosts(): List<Post> = listOf(
        Post(1, 101, "Fake: Learn Compose", "Offline body"),
        Post(1, 102, "Fake: MVVM rocks", "Repository pattern body")
    )
}
```

**`PostsViewModel.kt`:**

```kotlin
class PostsViewModel(
    private val repository: PostsRepository = PostsRepositoryImpl(),
    private val useFake: Boolean = false
) : ViewModel() {
    private val dataSource: PostsRepository =
        if (useFake) FakePostsRepository() else repository
    // use dataSource.getPosts() in load()
}
```

**`PostsScreen.kt`** — add toggle:

```kotlin
var useFake by remember { mutableStateOf(false) }
// Pass flag when creating ViewModel requires factory — for demo, log which repo in ViewModel init
```

For simple demo without custom factory, use two buttons calling preview functions or separate ViewModels.

## 8. How to Run

1. Default: live API posts.
2. Temporarily set `useFake = true` in ViewModel default param—see fake titles.
3. Log repository class name in ViewModel `init`.

## 9. Expected Output

Fake mode: titles start with `Fake:`; real mode: JSONPlaceholder data.

## 10. Practice Task

1. Add `UsersRepository` interface mirroring users API.
2. Write JVM test using `FakePostsRepository` and Turbine/flow test (optional).
3. Document RN Jest mock equivalent in practice notes.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot fake data list vs real API list.

Save as: `screenshots/10-architecture/05-repository-pattern.png`

## 13. Common Mistakes

- **ViewModel depends on Retrofit interface** — depend on repository abstraction.
- **No fake implementation** — harder to preview/test UI.
- **Repository with Android framework imports** — keep pure Kotlin when possible.
- **One repository for entire app** — split by feature domain.

## 14. Summary

Architecture-level repositories define **contracts** ViewModels trust. Implementation details (Retrofit, Room) stay hidden—just like RN service modules behind hooks. Interfaces + fakes make MVVM testable and preview-friendly.
