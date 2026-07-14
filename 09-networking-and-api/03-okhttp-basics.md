# OkHttp Basics

## 1. Goal

Understand OkHttp as the HTTP engine under Retrofit: configure timeouts, logging interceptors, and headers—the Android equivalent of Axios interceptors and `fetch` options.

## 2. Why This Matters for React Native Developers

Axios lets you attach request/response interceptors for auth tokens and logging. Retrofit delegates all of that to OkHttp. Even when you use Retrofit for APIs, you still configure OkHttp for timeouts, retry behavior, and debug logging. Knowing OkHttp prevents “magic” confusion when requests fail in production.

## 3. React Native Mental Model

```javascript
api.interceptors.request.use((config) => {
  config.headers.Authorization = `Bearer ${token}`;
  console.log('Request:', config.url);
  return config;
});
```

## 4. Jetpack Compose Mental Model

```kotlin
val client = OkHttpClient.Builder()
    .connectTimeout(30, TimeUnit.SECONDS)
    .addInterceptor { chain ->
        val request = chain.request().newBuilder()
            .header("X-Demo-Header", "RnComposeWorkbook")
            .build()
        chain.proceed(request)
    }
    .addInterceptor(HttpLoggingInterceptor().apply {
        level = HttpLoggingInterceptor.Level.BASIC
    })
    .build()
```

Application interceptors run for every request Retrofit makes with that client.

## 5. React Native vs Jetpack Compose Comparison

| Feature | React Native (Axios) | OkHttp |
|---------|----------------------|--------|
| Logging | `console.log` / interceptor | `HttpLoggingInterceptor` → Logcat |
| Headers | `config.headers` | `Request.Builder().header()` |
| Timeout | `timeout: 5000` | `connectTimeout`, `readTimeout` |
| Shared client | Single `axios.create()` instance | Single `OkHttpClient` passed to Retrofit |
| Retry | axios-retry plugin | Custom interceptor or coroutine retry |

## 6. Code Practice Setup

1. Reuse Retrofit dependencies from lesson 02.
2. Modify `RetrofitClient.kt` to expose a custom-configured `OkHttpClient`.
3. Keep `INTERNET` permission in the manifest.

## 7. Copy-Paste Working Code

**`app/src/main/java/com/example/rncomposeworkbook/data/remote/OkHttpConfig.kt`**

```kotlin
package com.example.rncomposeworkbook.data.remote

import android.util.Log
import okhttp3.Interceptor
import okhttp3.OkHttpClient
import okhttp3.logging.HttpLoggingInterceptor
import java.util.concurrent.TimeUnit

private const val TAG = "OkHttpDemo"

fun createWorkbookOkHttpClient(): OkHttpClient {
    val headerInterceptor = Interceptor { chain ->
        val original = chain.request()
        Log.d(TAG, "→ ${original.method} ${original.url}")

        val withHeader = original.newBuilder()
            .header("X-Workbook-Demo", "okhttp-lesson-03")
            .build()

        val response = chain.proceed(withHeader)
        Log.d(TAG, "← ${response.code} ${response.message}")
        response
    }

    val logging = HttpLoggingInterceptor { message ->
        Log.d("OkHttpBody", message)
    }.apply {
        level = HttpLoggingInterceptor.Level.BASIC
    }

    return OkHttpClient.Builder()
        .connectTimeout(15, TimeUnit.SECONDS)
        .readTimeout(15, TimeUnit.SECONDS)
        .addInterceptor(headerInterceptor)
        .addInterceptor(logging)
        .build()
}
```

**Update `RetrofitClient.kt`:**

```kotlin
package com.example.rncomposeworkbook.data.remote

import kotlinx.serialization.json.Json
import okhttp3.MediaType.Companion.toMediaType
import retrofit2.Retrofit
import com.jakewharton.retrofit2.converter.kotlinx.serialization.asConverterFactory

object RetrofitClient {
    private val json = Json { ignoreUnknownKeys = true }

    private val okHttp = createWorkbookOkHttpClient()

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

**`MainActivity.kt`** — fetch one post and show status:

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Button
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.rememberCoroutineScope
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.data.remote.RetrofitClient
import kotlinx.coroutines.launch

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                var status by remember { mutableStateOf("Tap to fetch post #1") }
                val scope = rememberCoroutineScope()

                Column(Modifier.fillMaxSize().padding(24.dp)) {
                    Text("OkHttp Basics Demo")
                    Text(status)
                    Button(onClick = {
                        scope.launch {
                            status = "Loading..."
                            runCatching {
                                val post = RetrofitClient.postsApi.getPost(1)
                                status = "Success: ${post.title}"
                            }.onFailure {
                                status = "Error: ${it.message}"
                            }
                        }
                    }) {
                        Text("Fetch Post")
                    }
                }
            }
        }
    }
}
```

## 8. How to Run

1. Run the app and tap **Fetch Post**.
2. Open Logcat and filter by `OkHttpDemo` and `OkHttpBody`.
3. Confirm you see request method/URL, response code, and basic body logging.

## 9. Expected Output

- **On screen:** `Success: sunt aut facere repellat...`
- **In Logcat:**
  - `OkHttpDemo: → GET https://jsonplaceholder.typicode.com/posts/1`
  - `OkHttpDemo: ← 200`
  - `OkHttpBody:` lines with response summary

## 10. Practice Task

1. Change logging level to `BODY` temporarily and compare Logcat verbosity.
2. Add a second interceptor that logs total request duration in milliseconds.
3. Simulate a slow network by setting `readTimeout` to 1 second and requesting a large endpoint—observe the timeout error.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot Logcat showing your custom `OkHttpDemo` logs plus the app success message.

Save as: `screenshots/09-networking/03-okhttp-basics.png`

## 13. Common Mistakes

- **Adding logging interceptor in production at `BODY` level** — leaks sensitive data; use `BASIC` or none in release builds.
- **Creating a new `OkHttpClient` per request** — wastes resources; share one client.
- **Confusing application vs network interceptors** — start with `addInterceptor`; network interceptors are for lower-level concerns.
- **Expecting interceptors to run on the main thread** — they run on OkHttp worker threads.

## 14. Summary

OkHttp is the transport layer Retrofit rides on. Configure it once with timeouts, headers, and logging—similar to Axios defaults and interceptors. For React Native developers, the mental shift is: HTTP debugging moves from Metro console to **Logcat**, and clients are explicit Gradle dependencies, not globals in the JS runtime.
