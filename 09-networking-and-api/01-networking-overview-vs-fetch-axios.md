# Networking Overview vs fetch / Axios

## 1. Goal

Understand how Android networking compares to `fetch` and Axios in React Native, and make your first live HTTP call from a Compose app using OkHttp against the public [JSONPlaceholder](https://jsonplaceholder.typicode.com) API.

## 2. Why This Matters for React Native Developers

In React Native you reach for `fetch` or Axios almost immediately when you need remote data. Android does not ship a single “built-in fetch” in the UI layer—you add a client library (OkHttp is the standard) and call it from Kotlin coroutines. Learning this stack early prevents confusion when later lessons introduce Retrofit, repositories, and ViewModels.

## 3. React Native Mental Model

```javascript
// Typical RN pattern
const response = await fetch('https://jsonplaceholder.typicode.com/posts/1');
const data = await response.json();
console.log(data.title);
```

- HTTP lives in JavaScript.
- You parse JSON manually or with helpers.
- Metro bundler does not require extra manifest permissions for network (though iOS ATS and Android cleartext rules still apply).

## 4. Jetpack Compose Mental Model

```kotlin
// Android pattern (simplified)
val client = OkHttpClient()
val request = Request.Builder()
    .url("https://jsonplaceholder.typicode.com/posts/1")
    .build()
// Call on a background thread / coroutine, parse JSON, update UI state
```

- HTTP runs in Kotlin on background threads (coroutines).
- You must declare `INTERNET` permission in `AndroidManifest.xml`.
- UI updates happen in Compose after state changes—never block the main thread.

## 5. React Native vs Jetpack Compose Comparison

| Topic | React Native | Jetpack Compose / Android |
|-------|--------------|---------------------------|
| Default client | `fetch` (built into JS runtime) | OkHttp / Retrofit (Gradle dependency) |
| Async style | `async/await` | `suspend` functions + coroutines |
| JSON parsing | `response.json()` | kotlinx.serialization, Moshi, or Gson |
| Permission | Usually implicit | `INTERNET` in manifest |
| Logging | `console.log` | Logcat + OkHttp logging interceptor |
| Where calls live | Component, hook, or service file | Repository / ViewModel (best practice) |

## 6. Code Practice Setup

1. Open your workbook project (`com.example.rncomposeworkbook`) in Android Studio.
2. Add OkHttp and coroutines dependencies (Retrofit comes in the next lesson; OkHttp alone is enough here).
3. Add `INTERNET` permission to the manifest.
4. Create package `com.example.rncomposeworkbook.network`.
5. Replace `MainActivity` content temporarily with the demo below.

**Gradle dependencies:**

```kotlin
// app/build.gradle.kts
dependencies {
    implementation("com.squareup.okhttp3:okhttp:4.12.0")
    implementation("com.squareup.okhttp3:logging-interceptor:4.12.0")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.9.0")
    implementation("androidx.lifecycle:lifecycle-runtime-compose:2.8.7")
}
```

**Manifest permission (required for any live API call):**

```xml
<!-- app/src/main/AndroidManifest.xml -->
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.INTERNET" />

    <application
        android:usesCleartextTraffic="true"
        ...>
        ...
    </application>
</manifest>
```

> `usesCleartextTraffic` is only needed for `http://` URLs. JSONPlaceholder uses `https://`, but enabling it helps when you test local dev servers later.

## 7. Copy-Paste Working Code

**`app/src/main/java/com/example/rncomposeworkbook/network/SimpleHttpDemo.kt`**

```kotlin
package com.example.rncomposeworkbook.network

import android.util.Log
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext
import okhttp3.OkHttpClient
import okhttp3.Request

private const val TAG = "NetworkingOverview"

suspend fun fetchPostTitle(): String = withContext(Dispatchers.IO) {
    val client = OkHttpClient()
    val request = Request.Builder()
        .url("https://jsonplaceholder.typicode.com/posts/1")
        .build()

    client.newCall(request).execute().use { response ->
        val body = response.body?.string().orEmpty()
        Log.d(TAG, "Response code: ${response.code}")
        Log.d(TAG, "Body: $body")
        // Quick parse without a serializer for this overview lesson
        val title = Regex(""""title"\s*:\s*"([^"]*)"""")
            .find(body)
            ?.groupValues
            ?.get(1)
            ?: "Could not parse title"
        title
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
import com.example.rncomposeworkbook.network.fetchPostTitle

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                var title by remember { mutableStateOf<String?>(null) }

                LaunchedEffect(Unit) {
                    title = fetchPostTitle()
                }

                Column(Modifier.fillMaxSize().padding(24.dp)) {
                    Text("Networking Overview Demo")
                    when (title) {
                        null -> CircularProgressIndicator()
                        else -> Text("Post title: $title")
                    }
                }
            }
        }
    }
}
```

## 8. How to Run

1. Sync Gradle after adding dependencies.
2. Confirm `INTERNET` permission is in the manifest.
3. Run the app on an emulator or device with network access.
4. Open **Logcat** and filter by `NetworkingOverview` to see the raw response.

## 9. Expected Output

- **On screen:** A loading spinner briefly, then `Post title: sunt aut facere repellat provident occaecati excepturi optio reprehenderit` (or similar—JSONPlaceholder post #1).
- **In Logcat:** HTTP 200 response code and JSON body logged under tag `NetworkingOverview`.

## 10. Practice Task

1. Change the URL to fetch post #5 (`/posts/5`) and display both `title` and `userId`.
2. Add a `Button` labeled **Reload** that re-fetches the post when tapped.
3. Log the response time (milliseconds) to Logcat.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Take a screenshot showing:
- The emulator with the post title visible on screen
- Logcat filtered to `NetworkingOverview` showing the HTTP response

Save as: `screenshots/09-networking/01-networking-overview.png`

## 13. Common Mistakes

- **Forgetting `INTERNET` permission** — the app builds but network calls fail silently or throw `UnknownHostException`.
- **Calling OkHttp on the main thread** — always use `withContext(Dispatchers.IO)` or Retrofit `suspend` functions.
- **Parsing JSON with string hacks in production** — fine for this overview; use kotlinx.serialization or Moshi starting in lesson 04.
- **Testing without network** — emulator needs internet; airplane mode causes endless loading.

## 14. Summary

React Native gives you `fetch` out of the box; Android uses OkHttp (and usually Retrofit) added via Gradle. Both ecosystems need async handling—`async/await` in JS, coroutines in Kotlin. Your first Compose networking step is: add dependencies, declare `INTERNET`, call the API off the main thread, and drive UI with state.
