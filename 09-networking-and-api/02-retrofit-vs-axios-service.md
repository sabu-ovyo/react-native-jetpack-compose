# Retrofit vs Axios Service

## 1. Goal

Define a typed HTTP service with Retrofit—the Android equivalent of an Axios instance with method definitions—and fetch a list of posts from JSONPlaceholder.

## 2. Why This Matters for React Native Developers

Axios encourages a central client with typed methods (`api.get('/posts')`). Retrofit does the same in Kotlin: you declare an interface, Retrofit generates the implementation, and you call `suspend` functions instead of chaining `.then()`. If you have used Axios interceptors and base URLs, Retrofit’s `OkHttpClient` setup will feel familiar.

## 3. React Native Mental Model

```javascript
import axios from 'axios';

const api = axios.create({
  baseURL: 'https://jsonplaceholder.typicode.com',
});

export async function getPosts() {
  const { data } = await api.get('/posts');
  return data;
}
```

## 4. Jetpack Compose Mental Model

```kotlin
interface PostsApiService {
    @GET("posts")
    suspend fun getPosts(): List<Post>
}

val retrofit = Retrofit.Builder()
    .baseUrl("https://jsonplaceholder.typicode.com/")
    .addConverterFactory(Json.asConverterFactory("application/json".toMediaType()))
    .build()

val api = retrofit.create(PostsApiService::class.java)
```

Retrofit turns your interface into a real HTTP client at runtime.

## 5. React Native vs Jetpack Compose Comparison

| Concept | Axios | Retrofit |
|---------|-------|----------|
| Client setup | `axios.create({ baseURL })` | `Retrofit.Builder().baseUrl(...)` |
| Endpoint definition | Function wrappers | Interface with `@GET`, `@POST` annotations |
| Async | `async/await` | `suspend` functions |
| Interceptors | `axios.interceptors` | OkHttp `Interceptor` on shared client |
| Response typing | TypeScript interfaces | Kotlin `data class` return types |
| Instance access | Export `api` singleton | `retrofit.create(ApiService::class.java)` |

## 6. Code Practice Setup

1. Ensure lesson 01 dependencies are present, then add Retrofit and kotlinx.serialization converter.
2. Add the serialization plugin to `app/build.gradle.kts`.
3. Create `com.example.rncomposeworkbook.data.remote`.
4. Confirm `INTERNET` permission in the manifest.

**Gradle:**

```kotlin
// app/build.gradle.kts
plugins {
    id("org.jetbrains.kotlin.plugin.serialization")
}

dependencies {
    implementation("com.squareup.retrofit2:retrofit:2.11.0")
    implementation("com.squareup.okhttp3:okhttp:4.12.0")
    implementation("com.squareup.okhttp3:logging-interceptor:4.12.0")
    implementation("com.jakewharton.retrofit:retrofit2-kotlinx-serialization-converter:1.0.0")
    implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:1.7.3")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.9.0")
    implementation("androidx.lifecycle:lifecycle-runtime-compose:2.8.7")
}
```

## 7. Copy-Paste Working Code

**`app/src/main/java/com/example/rncomposeworkbook/data/model/Post.kt`**

```kotlin
package com.example.rncomposeworkbook.data.model

import kotlinx.serialization.Serializable

@Serializable
data class Post(
    val userId: Int,
    val id: Int,
    val title: String,
    val body: String
)
```

**`app/src/main/java/com/example/rncomposeworkbook/data/remote/PostsApiService.kt`**

```kotlin
package com.example.rncomposeworkbook.data.remote

import com.example.rncomposeworkbook.data.model.Post
import retrofit2.http.GET
import retrofit2.http.Path

interface PostsApiService {
    @GET("posts")
    suspend fun getPosts(): List<Post>

    @GET("posts/{id}")
    suspend fun getPost(@Path("id") id: Int): Post
}
```

**`app/src/main/java/com/example/rncomposeworkbook/data/remote/RetrofitClient.kt`**

```kotlin
package com.example.rncomposeworkbook.data.remote

import kotlinx.serialization.json.Json
import okhttp3.MediaType.Companion.toMediaType
import okhttp3.OkHttpClient
import okhttp3.logging.HttpLoggingInterceptor
import retrofit2.Retrofit
import com.jakewharton.retrofit2.converter.kotlinx.serialization.asConverterFactory

object RetrofitClient {
    private val json = Json { ignoreUnknownKeys = true }

    private val okHttp = OkHttpClient.Builder()
        .addInterceptor(
            HttpLoggingInterceptor().apply {
                level = HttpLoggingInterceptor.Level.BODY
            }
        )
        .build()

    val postsApi: PostsApiService by lazy {
        Retrofit.Builder()
            .baseUrl("https://jsonplaceholder.typicode.com/")
            .client(okHttp)
            .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
            .build()
            .create(PostsApiService::class.java)
    }
}
```

**`app/src/main/java/com/example/rncomposeworkbook/MainActivity.kt`**

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.CircularProgressIndicator
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.data.remote.RetrofitClient

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                var countText by remember { mutableStateOf<String?>(null) }

                LaunchedEffect(Unit) {
                    val posts = RetrofitClient.postsApi.getPosts()
                    countText = "Loaded ${posts.size} posts. First: ${posts.first().title}"
                }

                Column(Modifier.fillMaxSize().padding(24.dp)) {
                    Text("Retrofit vs Axios Demo")
                    when (countText) {
                        null -> CircularProgressIndicator()
                        else -> Text(countText!!)
                    }
                }
            }
        }
    }
}
```

## 8. How to Run

1. Sync Gradle (serialization plugin must apply successfully).
2. Run on emulator/device with internet.
3. Watch Logcat for OkHttp `BODY` logs showing the `/posts` request.

## 9. Expected Output

- **On screen:** `Loaded 100 posts. First: sunt aut facere...`
- **In Logcat:** Full HTTP request/response logged by the logging interceptor.

## 10. Practice Task

1. Add a `getPost(id: Int)` call and show a single post’s `body` on screen.
2. Extract the base URL into a `BuildConfig` or `const val` so it is easy to swap for a staging server.
3. Compare mentally: write the equivalent Axios `api.get('/posts')` in a comment above `PostsApiService`.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot the app showing the loaded post count and Logcat with the Retrofit/OkHttp request.

Save as: `screenshots/09-networking/02-retrofit-vs-axios.png`

## 13. Common Mistakes

- **Missing trailing slash on `baseUrl`** — Retrofit requires `https://jsonplaceholder.typicode.com/` (note the `/`).
- **Forgetting serialization plugin** — build fails with converter errors.
- **Return type mismatch** — `/posts` returns an array; use `List<Post>`, not `Post`.
- **No `ignoreUnknownKeys`** — extra JSON fields crash parsing unless you opt in.

## 14. Summary

Retrofit is Android’s declarative HTTP layer—think Axios interface + code generation. Define an annotated Kotlin interface, build a Retrofit instance with a JSON converter, and call `suspend` functions from coroutines. This pattern scales to repositories and ViewModels in later lessons.
