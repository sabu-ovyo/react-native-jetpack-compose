# Dependency Injection Intro

## 1. Goal

Understand dependency injection (DI) without a framework first: pass repositories and use cases into ViewModels via constructors—like injecting services into RN hooks instead of importing singletons everywhere.

## 2. Why This Matters for React Native Developers

RN projects often use `import api from './api'` (module singleton). DI means classes **receive** dependencies—easier to swap fakes in tests and clearer dependencies in constructors. Hilt automates this; manual DI teaches the concept.

## 3. React Native Mental Model

```javascript
// Manual DI in test
const { result } = renderHook(() => usePosts(fakeApi));

// Production
export function usePosts(api = defaultApi) { ... }
```

## 4. Jetpack Compose Mental Model

```kotlin
class PostsViewModel(
    private val getPosts: GetFilteredPostsUseCase,
    private val repository: PostsRepository
) : ViewModel()
```

Default parameters are “poor man’s DI” until Hilt provides instances.

## 5. React Native vs Jetpack Compose Comparison

| Topic | RN | Android |
|-------|-----|---------|
| Default import | Module singleton | `RetrofitClient` object |
| Test override | Pass mock param | Fake constructor args / Hilt test modules |
| Graph complexity | Usually informal | Hilt/Dagger graphs |
| Service locator | `getInstance()` anti-pattern | Avoid `NetworkModule` in ViewModel |

## 6. Code Practice Setup

1. Create `com.example.rncomposeworkbook.di.ManualAppContainer`.
2. Wire ViewModel factory or default args from container.

## 7. Copy-Paste Working Code

**`app/src/main/java/com/example/rncomposeworkbook/di/ManualAppContainer.kt`**

```kotlin
package com.example.rncomposeworkbook.di

import com.example.rncomposeworkbook.data.remote.NetworkModule
import com.example.rncomposeworkbook.data.repository.PostsRepository
import com.example.rncomposeworkbook.data.repository.PostsRepositoryImpl
import com.example.rncomposeworkbook.domain.usecase.GetFilteredPostsUseCase

class ManualAppContainer {
    val postsRepository: PostsRepository by lazy {
        PostsRepositoryImpl(NetworkModule.postsApi)
    }

    val getFilteredPostsUseCase: GetFilteredPostsUseCase by lazy {
        GetFilteredPostsUseCase(postsRepository)
    }
}
```

**`app/src/main/java/com/example/rncomposeworkbook/RnWorkbookApp.kt`**

```kotlin
package com.example.rncomposeworkbook

import android.app.Application
import com.example.rncomposeworkbook.di.ManualAppContainer

class RnWorkbookApp : Application() {
    lateinit var container: ManualAppContainer
        private set

    override fun onCreate() {
        super.onCreate()
        container = ManualAppContainer()
    }
}
```

Register in manifest:

```xml
<application android:name=".RnWorkbookApp" ...>
```

**`PostsViewModel.kt`:**

```kotlin
class PostsViewModel(
    getFilteredPostsUseCase: GetFilteredPostsUseCase? = null
) : ViewModel() {
    private val useCase: GetFilteredPostsUseCase = getFilteredPostsUseCase
        ?: (RnWorkbookAppHolder.container.getFilteredPostsUseCase)

    // use useCase in refresh()
}
```

**`RnWorkbookAppHolder.kt`** (simple access for demo):

```kotlin
object RnWorkbookAppHolder {
    lateinit var container: ManualAppContainer
}
```

Initialize in `RnWorkbookApp.onCreate`: `RnWorkbookAppHolder.container = container`

## 8. How to Run

App loads posts through use case wired by `ManualAppContainer`. Log `container.hashCode()` once at startup.

## 9. Expected Output

Same posts UI; dependencies created lazily in one place—not scattered `PostsRepositoryImpl()` in every ViewModel.

## 10. Practice Task

1. Remove default `PostsRepositoryImpl()` from ViewModels; require container wiring.
2. Pass `FakePostsRepository` through container for debug build flavor (conceptual).
3. List three RN imports you would replace with constructor injection.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot Logcat showing container init + working posts list.

Save as: `screenshots/10-architecture/08-di-intro.png`

## 13. Common Mistakes

- **God object container** — grows forever; Hilt splits modules later.
- **ViewModel calling `NetworkModule` directly** — inject repository/use case.
- **Creating new container per screen** — single app-scoped container.
- **Static singletons everywhere** — hard to test; prefer explicit graph.

## 14. Summary

DI means dependencies are supplied, not looked up globally—constructor parameters in ViewModels, wired from an app container. RN developers can map this to passing `api` mocks into hooks. Manual DI prepares you for Hilt in the next lesson.
