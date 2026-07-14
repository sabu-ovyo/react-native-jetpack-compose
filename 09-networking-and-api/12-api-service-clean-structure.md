# API Service Clean Structure

## 1. Goal

Organize networking code into a maintainable package structure—remote services, DTOs, repositories, and DI-ready modules—mirroring a clean `api/` + `services/` folder layout in React Native.

## 2. Why This Matters for React Native Developers

As RN apps grow, you split `api.ts`, `types/`, and `hooks/` per feature. Android Compose projects do the same with packages: `data.remote`, `data.model`, `data.repository`, `ui.feature`. A consistent structure makes onboarding and Hilt wiring easier in the next workbook section.

## 3. React Native Mental Model

```
src/
  api/
    client.ts
    posts.ts
  types/
    post.ts
  hooks/
    usePosts.ts
  screens/
    PostsScreen.tsx
```

## 4. Jetpack Compose Mental Model

```
com.example.rncomposeworkbook/
  data/
    model/       Post.kt, CreatePostRequest.kt
    remote/      PostsApiService.kt, RetrofitClient.kt, NetworkModule.kt
    repository/  PostsRepository.kt
  ui/
    posts/       PostsScreen.kt, PostsViewModel.kt, PostRow.kt
    common/      UiState.kt
  di/            AppModule.kt (optional until Hilt lesson)
```

## 5. React Native vs Jetpack Compose Comparison

| RN folder | Android package |
|-----------|-----------------|
| `api/client.ts` | `RetrofitClient.kt` / `NetworkModule.kt` |
| `api/posts.ts` | `PostsApiService.kt` |
| `types/post.ts` | `data/model/Post.kt` |
| `services/postsRepository.ts` | `PostsRepository.kt` |
| `hooks/usePosts.ts` | `PostsViewModel.kt` |
| `screens/PostsScreen.tsx` | `PostsScreen.kt` |

## 6. Code Practice Setup

1. Refactor prior lesson files into the package tree above.
2. Keep one Retrofit instance (`RetrofitClient` or `NetworkModule`).
3. Ensure manifest still has `INTERNET` permission.

## 7. Copy-Paste Working Code

**Recommended file layout with paths:**

| Path | Responsibility |
|------|----------------|
| `data/remote/PostsApiService.kt` | Retrofit interface |
| `data/remote/OkHttpConfig.kt` | Shared OkHttp client |
| `data/remote/RetrofitClient.kt` | Singleton Retrofit + API |
| `data/remote/NetworkErrorMapper.kt` | Throwable → user string |
| `data/model/Post.kt` | Serializable DTOs |
| `data/repository/PostsRepository.kt` | Interface + impl |
| `ui/common/UiState.kt` | Loading/Success/Error |
| `ui/posts/PostsViewModel.kt` | StateFlow + coroutines |
| `ui/posts/PostsScreen.kt` | Compose UI |
| `ui/posts/PostRow.kt` | List item |

**`app/src/main/java/com/example/rncomposeworkbook/data/remote/NetworkModule.kt`**

```kotlin
package com.example.rncomposeworkbook.data.remote

import kotlinx.serialization.json.Json
import okhttp3.MediaType.Companion.toMediaType
import retrofit2.Retrofit
import com.jakewharton.retrofit2.converter.kotlinx.serialization.asConverterFactory

object NetworkModule {
    private const val BASE_URL = "https://jsonplaceholder.typicode.com/"

    private val json = Json {
        ignoreUnknownKeys = true
        coerceInputValues = true
    }

    private val retrofit: Retrofit by lazy {
        Retrofit.Builder()
            .baseUrl(BASE_URL)
            .client(createWorkbookOkHttpClient())
            .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
            .build()
    }

    val postsApi: PostsApiService by lazy {
        retrofit.create(PostsApiService::class.java)
    }
}
```

**Update repository to use `NetworkModule.postsApi` instead of `RetrofitClient`.**

**`app/src/main/java/com/example/rncomposeworkbook/MainActivity.kt`**

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.material3.MaterialTheme
import com.example.rncomposeworkbook.ui.posts.PostsScreen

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
```

**Manifest reminder:**

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

## 8. How to Run

1. Move files into packages; fix imports Android Studio suggests.
2. Delete duplicate `RetrofitClient` if `NetworkModule` replaces it.
3. Run app—behavior unchanged, structure cleaner.

## 9. Expected Output

Same posts list as lesson 09, but project tree matches the table above. Logcat still shows OkHttp logs from shared client.

## 10. Practice Task

1. Add `users` feature folder: `UsersApiService`, `UsersRepository`, `UsersViewModel`, `UsersScreen`.
2. Document your tree in `practice-log` noting which RN folder each package maps to.
3. Prepare `di/AppModule.kt` empty object with comments for Hilt lesson.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot Android Studio Project view showing `data/` and `ui/posts/` packages + running app.

Save as: `screenshots/09-networking/12-clean-structure.png`

## 13. Common Mistakes

- **ViewModel importing Retrofit directly** — breaks layering; use repository only.
- **Multiple Retrofit instances** — wastes connections; centralize in `NetworkModule`.
- **DTOs in UI package** — keep models under `data.model`.
- **Giant `ApiService` for 50 endpoints** — split by domain (`PostsApi`, `UsersApi`) when growing.

## 14. Summary

Clean networking structure separates remote APIs, models, repositories, and UI—just like RN `api/`, `types/`, and `hooks/`. Centralize Retrofit/OkHttp configuration, map errors once, and keep ViewModels thin. This layout is the bridge into architecture, Hilt, and feature-based modules in section 10.
