# API Model Data Class

## 1. Goal

Design Kotlin `data class` models that accurately represent JSONPlaceholder API responses, including nested objects and lists—the Android equivalent of TypeScript API types.

## 2. Why This Matters for React Native Developers

You already define `type Post = { ... }` before using API data in components. Kotlin `data class` models serve the same contract role but are enforced at runtime by serializers. Getting models right early prevents mysterious parse crashes and shapes how your UI and repository layers look.

## 3. React Native Mental Model

```typescript
type Post = {
  userId: number;
  id: number;
  title: string;
  body: string;
};

type Album = {
  userId: number;
  id: number;
  title: string;
};
```

## 4. Jetpack Compose Mental Model

```kotlin
@Serializable
data class Post(val userId: Int, val id: Int, val title: String, val body: String)

@Serializable
data class Album(val userId: Int, val id: Int, val title: String)
```

Models live in a `data/model` package, separate from UI and network interfaces—similar to `types/api.ts` in RN projects.

## 5. React Native vs Jetpack Compose Comparison

| Aspect | TypeScript type | Kotlin data class |
|--------|-----------------|-------------------|
| Immutability | Convention | Built-in `val` properties |
| Copy with changes | Spread `{ ...post, title }` | `post.copy(title = "new")` |
| Equality | Reference unless normalized | Structural `==` by default |
| Serialization | External | `@Serializable` annotation |
| Location | `types/` folder | `data/model/` package |

## 6. Code Practice Setup

1. Continue using Retrofit + kotlinx.serialization from previous lessons.
2. Create `com.example.rncomposeworkbook.data.model` with multiple related models.
3. Extend `PostsApiService` with albums and photos endpoints.

## 7. Copy-Paste Working Code

**`app/src/main/java/com/example/rncomposeworkbook/data/model/Album.kt`**

```kotlin
package com.example.rncomposeworkbook.data.model

import kotlinx.serialization.Serializable

@Serializable
data class Album(
    val userId: Int,
    val id: Int,
    val title: String
)
```

**`app/src/main/java/com/example/rncomposeworkbook/data/model/Photo.kt`**

```kotlin
package com.example.rncomposeworkbook.data.model

import kotlinx.serialization.Serializable

@Serializable
data class Photo(
    val albumId: Int,
    val id: Int,
    val title: String,
    val url: String,
    val thumbnailUrl: String
)
```

**`app/src/main/java/com/example/rncomposeworkbook/data/remote/PostsApiService.kt`**

```kotlin
package com.example.rncomposeworkbook.data.remote

import com.example.rncomposeworkbook.data.model.Album
import com.example.rncomposeworkbook.data.model.Photo
import com.example.rncomposeworkbook.data.model.Post
import retrofit2.http.GET
import retrofit2.http.Path
import retrofit2.http.Query

interface PostsApiService {
    @GET("posts")
    suspend fun getPosts(): List<Post>

    @GET("albums")
    suspend fun getAlbums(): List<Album>

    @GET("albums/{albumId}/photos")
    suspend fun getPhotosForAlbum(@Path("albumId") albumId: Int): List<Photo>

    @GET("posts")
    suspend fun getPostsByUser(@Query("userId") userId: Int): List<Post>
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
import com.example.rncomposeworkbook.data.model.Album
import com.example.rncomposeworkbook.data.remote.RetrofitClient

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                var albums by remember { mutableStateOf<List<Album>>(emptyList()) }

                LaunchedEffect(Unit) {
                    albums = RetrofitClient.postsApi.getAlbums().take(10)
                }

                Column(Modifier.fillMaxSize().padding(16.dp)) {
                    Text("API Models — Albums")
                    LazyColumn {
                        items(albums, key = { it.id }) { album ->
                            Text("#${album.id}: ${album.title}")
                        }
                    }
                }
            }
        }
    }
}
```

## 8. How to Run

1. Sync and run the app.
2. Albums load from JSONPlaceholder `/albums`.
3. Optionally log `album.copy(title = "Updated")` in Logcat to practice immutable updates.

## 9. Expected Output

List of album titles such as `quidem molestiae enim`, `sunt quas iusto`, etc., with numeric ids.

## 10. Practice Task

1. Fetch photos for album #1 and display `thumbnailUrl` text (image loading comes later).
2. Add a `UiPost` model that maps `Post` to UI-friendly fields (`displayTitle`, `shortBody`).
3. Group albums by `userId` in memory and show section headers in the list.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot the albums list rendered in the emulator.

Save as: `screenshots/09-networking/05-api-model-data-class.png`

## 13. Common Mistakes

- **Using `var` in models** — prefer immutable `val`; UI state mutates elsewhere.
- **Duplicating models per screen** — share API models; add UI mappers only when needed.
- **Wrong id types** — JSONPlaceholder ids are `Int`; using `String` breaks parsing.
- **Putting `@Composable` logic inside models** — keep models pure data.

## 14. Summary

API models are Kotlin `data class` + `@Serializable` types—the same role as TypeScript interfaces in RN. Keep them in a dedicated package, mirror JSON field names, and use `copy()` for immutable updates. Correct models make Retrofit calls, repositories, and Compose UI predictable.
