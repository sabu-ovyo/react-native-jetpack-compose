# Kotlinx Serialization or Moshi

## 1. Goal

Convert JSON responses into Kotlin `data class` instances using kotlinx.serialization (recommended for modern Compose projects) and understand when Moshi is a reasonable alternative.

## 2. Why This Matters for React Native Developers

In TypeScript you define interfaces and trust `JSON.parse` or Axios to map fields. Kotlin requires an explicit serializer—kotlinx.serialization annotations or Moshi adapters—to turn JSON into typed objects. Mismatched field names or missing defaults cause runtime parse errors, just like malformed API contracts in RN.

## 3. React Native Mental Model

```typescript
interface Post {
  id: number;
  title: string;
}

const post: Post = await response.json();
```

TypeScript types are erased at runtime; Kotlin serializers are real code used at runtime.

## 4. Jetpack Compose Mental Model

```kotlin
@Serializable
data class Post(
    val id: Int,
    val title: String,
    @SerialName("user_id") val userId: Int = 0
)
```

Retrofit’s converter calls the serializer automatically when your API method returns `Post` or `List<Post>`.

## 5. React Native vs Jetpack Compose Comparison

| Topic | React Native / TS | Kotlin |
|-------|-------------------|--------|
| Schema definition | `interface` / `type` | `@Serializable data class` |
| Unknown JSON keys | Ignored by default | Must set `ignoreUnknownKeys = true` in Json config |
| Optional fields | `field?: string` | Nullable `String?` or default values |
| Renamed API fields | Manual mapping | `@SerialName("snake_case")` |
| Library choice | Built-in JSON | kotlinx.serialization or Moshi |

## 6. Code Practice Setup

1. Apply `org.jetbrains.kotlin.plugin.serialization` in `app/build.gradle.kts`.
2. Use Retrofit + kotlinx-serialization converter from lesson 02.
3. Create models in `com.example.rncomposeworkbook.data.model`.

**Gradle (serialization):**

```kotlin
plugins {
    id("org.jetbrains.kotlin.plugin.serialization")
}

dependencies {
    implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:1.7.3")
    implementation("com.jakewharton.retrofit:retrofit2-kotlinx-serialization-converter:1.0.0")
}
```

**Optional Moshi alternative (comment in workbook, not required to run demo):**

```kotlin
// implementation("com.squareup.moshi:moshi-kotlin:1.15.1")
// implementation("com.squareup.retrofit2:converter-moshi:2.11.0")
```

## 7. Copy-Paste Working Code

**`app/src/main/java/com/example/rncomposeworkbook/data/model/Post.kt`**

```kotlin
package com.example.rncomposeworkbook.data.model

import kotlinx.serialization.SerialName
import kotlinx.serialization.Serializable

@Serializable
data class Post(
    val userId: Int,
    val id: Int,
    val title: String,
    val body: String
)

@Serializable
data class Comment(
    val postId: Int,
    val id: Int,
    val name: String,
    val email: String,
    val body: String
)
```

**`app/src/main/java/com/example/rncomposeworkbook/data/model/User.kt`** — demonstrates `@SerialName`:

```kotlin
package com.example.rncomposeworkbook.data.model

import kotlinx.serialization.SerialName
import kotlinx.serialization.Serializable

@Serializable
data class User(
    val id: Int,
    val name: String,
    @SerialName("username") val userName: String,
    val email: String
)
```

**`app/src/main/java/com/example/rncomposeworkbook/data/remote/PostsApiService.kt`** — add users endpoint:

```kotlin
package com.example.rncomposeworkbook.data.remote

import com.example.rncomposeworkbook.data.model.Post
import com.example.rncomposeworkbook.data.model.User
import retrofit2.http.GET
import retrofit2.http.Path

interface PostsApiService {
    @GET("posts")
    suspend fun getPosts(): List<Post>

    @GET("posts/{id}")
    suspend fun getPost(@Path("id") id: Int): Post

    @GET("users")
    suspend fun getUsers(): List<User>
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
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.data.model.User
import com.example.rncomposeworkbook.data.remote.RetrofitClient

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                var users by remember { mutableStateOf<List<User>>(emptyList()) }

                LaunchedEffect(Unit) {
                    users = RetrofitClient.postsApi.getUsers()
                }

                Column(Modifier.fillMaxSize().padding(16.dp)) {
                    Text("Serialization Demo — Users")
                    LazyColumn {
                        items(users, key = { it.id }) { user ->
                            Text("${user.name} (@${user.userName})")
                        }
                    }
                }
            }
        }
    }
}
```

## 8. How to Run

1. Sync Gradle after adding the serialization plugin.
2. Run the app—users load from `https://jsonplaceholder.typicode.com/users`.
3. If parsing fails, read Logcat for `SerializationException` stack traces.

## 9. Expected Output

A scrollable list of 10 users, e.g. `Leanne Graham (@Bret)`, `Ervin Howell (@Antonette)`, etc.

## 10. Practice Task

1. Add a `Comment` model and fetch `/posts/1/comments`.
2. Intentionally rename a property without `@SerialName` and observe the parse error—then fix it.
3. Write a one-line comment in your workbook comparing Moshi vs kotlinx.serialization tradeoffs for your team.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot the user list on the emulator.

Save as: `screenshots/09-networking/04-serialization.png`

## 13. Common Mistakes

- **Missing `@Serializable`** — Retrofit converter cannot deserialize the class.
- **Non-nullable field absent in JSON** — use defaults or `String?`.
- **Forgetting `ignoreUnknownKeys`** — API adds fields and app crashes in strict mode.
- **Mixing Moshi and kotlinx converters** on one Retrofit instance — pick one converter factory per client.

## 14. Summary

JSON does not become Kotlin objects automatically—you declare `@Serializable data class` models and configure a Retrofit converter. This is the Android equivalent of TypeScript API types plus a parser. kotlinx.serialization is the modern default; Moshi remains popular in older codebases. Always align property names with API JSON or use `@SerialName`.
