# Hilt Basics

## 1. Goal

Set up **Hilt** for dependency injection in your workbook project and inject `PostsRepository` into a ViewModel—Android’s standard DI framework (more ceremony than RN, but scales).

## 2. Why This Matters for React Native Developers

RN rarely uses a DI framework; module imports suffice. Large Android apps use Hilt to auto-wire ViewModels, repositories, and Retrofit without manual containers. The setup cost is real—this lesson documents Gradle steps honestly and provides a minimal working graph.

## 3. React Native Mental Model

No direct equivalent. Closest: Expo modules / Inversify in TypeScript, or passing deps into hooks manually.

## 4. Jetpack Compose Mental Model

```kotlin
@HiltViewModel
class PostsViewModel @Inject constructor(
    private val repository: PostsRepository
) : ViewModel()

@Composable
fun PostsScreen(viewModel: PostsViewModel = hiltViewModel()) { ... }
```

Hilt generates wiring from `@Module` `@Provides` / `@Binds` declarations.

## 5. React Native vs Jetpack Compose Comparison

| RN | Hilt |
|----|------|
| `import api from './api'` | `@Inject constructor` |
| Manual mock in tests | `@TestInstallIn` modules |
| No compile-time graph | Dagger compile-time validation |
| Setup: none | Gradle plugins + kapt + `@HiltAndroidApp` |

## 6. Code Practice Setup

**Project-level `build.gradle.kts`:**

```kotlin
plugins {
    id("com.google.dagger.hilt.android") version "2.52" apply false
}
```

**App-level `app/build.gradle.kts`:**

```kotlin
plugins {
    id("com.google.dagger.hilt.android")
    id("kotlin-kapt")
}

dependencies {
    implementation("com.google.dagger:hilt-android:2.52")
    kapt("com.google.dagger:hilt-compiler:2.52")
    implementation("androidx.hilt:hilt-navigation-compose:1.2.0")
}
```

**Note:** Hilt adds build time via kapt. For tiny demos, manual DI (lesson 08) is valid—Hilt pays off as graphs grow.

## 7. Copy-Paste Working Code

**`app/src/main/java/com/example/rncomposeworkbook/RnWorkbookApp.kt`**

```kotlin
package com.example.rncomposeworkbook

import android.app.Application
import dagger.hilt.android.HiltAndroidApp

@HiltAndroidApp
class RnWorkbookApp : Application()
```

**Manifest:**

```xml
<application android:name=".RnWorkbookApp" ...>
```

**`app/src/main/java/com/example/rncomposeworkbook/di/NetworkModule.kt`**

```kotlin
package com.example.rncomposeworkbook.di

import com.example.rncomposeworkbook.data.remote.PostsApiService
import com.example.rncomposeworkbook.data.remote.createWorkbookOkHttpClient
import com.jakewharton.retrofit2.converter.kotlinx.serialization.asConverterFactory
import dagger.Module
import dagger.Provides
import dagger.hilt.InstallIn
import dagger.hilt.components.SingletonComponent
import kotlinx.serialization.json.Json
import okhttp3.MediaType.Companion.toMediaType
import retrofit2.Retrofit
import javax.inject.Singleton

@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {

    @Provides
    @Singleton
    fun provideRetrofit(): Retrofit {
        val json = Json { ignoreUnknownKeys = true }
        return Retrofit.Builder()
            .baseUrl("https://jsonplaceholder.typicode.com/")
            .client(createWorkbookOkHttpClient())
            .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
            .build()
    }

    @Provides
    @Singleton
    fun providePostsApi(retrofit: Retrofit): PostsApiService =
        retrofit.create(PostsApiService::class.java)
}
```

**`app/src/main/java/com/example/rncomposeworkbook/di/RepositoryModule.kt`**

```kotlin
package com.example.rncomposeworkbook.di

import com.example.rncomposeworkbook.data.remote.PostsApiService
import com.example.rncomposeworkbook.data.repository.PostsRepository
import com.example.rncomposeworkbook.data.repository.PostsRepositoryImpl
import dagger.Binds
import dagger.Module
import dagger.hilt.InstallIn
import dagger.hilt.components.SingletonComponent
import javax.inject.Singleton

@Module
@InstallIn(SingletonComponent::class)
abstract class RepositoryModule {
    @Binds
    @Singleton
    abstract fun bindPostsRepository(impl: PostsRepositoryImpl): PostsRepository
}
```

**`PostsRepositoryImpl.kt`** — add `@Inject constructor`:

```kotlin
class PostsRepositoryImpl @Inject constructor(
    private val api: PostsApiService
) : PostsRepository { ... }
```

**`PostsViewModel.kt`:**

```kotlin
import dagger.hilt.android.lifecycle.HiltViewModel
import javax.inject.Inject

@HiltViewModel
class PostsViewModel @Inject constructor(
    private val repository: PostsRepository
) : ViewModel() { ... }
```

**`MainActivity.kt`:**

```kotlin
import dagger.hilt.android.AndroidEntryPoint

@AndroidEntryPoint
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                val viewModel: PostsViewModel = androidx.hilt.navigation.compose.hiltViewModel()
                PostsScreen(viewModel)
            }
        }
    }
}
```

## 8. How to Run

1. Sync Gradle; wait for kapt/Hilt code generation (first build slower).
2. Fix any missing `@HiltAndroidApp` / `@AndroidEntryPoint` errors.
3. Run app—posts load with injected repository.

## 9. Expected Output

Posts list works identically to manual DI; Logcat shows no duplicate Retrofit instances.

## 10. Practice Task

1. Add `@Provides` for `GetFilteredPostsUseCase` or inject repository into use case via `@Inject`.
2. Read generated `Hilt_*` class in `build/` to demystify codegen.
3. Note in practice log: when Hilt is worth it vs overkill for your app size.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot successful build + posts screen after Hilt migration.

Save as: `screenshots/10-architecture/09-hilt-basics.png`

## 13. Common Mistakes

- **Missing `@HiltAndroidApp` on Application** — runtime crash at startup.
- **ViewModel without `@HiltViewModel` + `@Inject`** — injection fails.
- **Activity without `@AndroidEntryPoint`** — cannot use `hiltViewModel()`.
- **Providing Retrofit multiple times** — mark `@Singleton` on network providers.
- **Forgetting kapt** — Hilt processor does not run.

## 14. Summary

Hilt automates the manual container from lesson 08: annotate Application, Activity, ViewModel, and modules; Gradle+kapt generates the graph. Setup is heavier than RN imports, but standard for production Android. Start minimal—network + one repository—and expand modules per feature.
