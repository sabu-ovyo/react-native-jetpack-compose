# Basic POST Request

## 1. Goal

Send a POST request with a JSON body to JSONPlaceholder using Retrofit—the Android equivalent of `axios.post('/posts', payload)`.

## 2. Why This Matters for React Native Developers

Reading data dominates tutorials, but real apps create resources: sign-up forms, comments, todos. POST in Retrofit uses `@POST` + `@Body`, similar to Axios POST with a typed payload object.

## 3. React Native Mental Model

```javascript
const newPost = { title: 'Hello', body: 'World', userId: 1 };
const { data } = await api.post('/posts', newPost);
console.log('Created id:', data.id);
```

JSONPlaceholder fakes creation and returns `id: 101`—fine for learning.

## 4. Jetpack Compose Mental Model

```kotlin
@POST("posts")
suspend fun createPost(@Body post: CreatePostRequest): Post

val created = api.createPost(CreatePostRequest(title = "Hello", body = "World", userId = 1))
```

## 5. React Native vs Jetpack Compose Comparison

| Task | Axios | Retrofit |
|------|-------|----------|
| POST JSON body | Second argument object | `@Body` parameter |
| Headers | Config per request | `@Header` or interceptor |
| Response type | Generic on `post<T>` | Return type on `suspend fun` |
| Form data | `FormData` | `@Multipart` (later topic) |
| Error status | `catch` on rejection | Exceptions or `Response<T>` wrapper |

## 6. Code Practice Setup

1. Extend `PostsApiService` with create endpoint.
2. Add request DTO `CreatePostRequest` (no `id` field).
3. Build simple form UI in Compose with two `OutlinedTextField`s and a submit button.

## 7. Copy-Paste Working Code

**`app/src/main/java/com/example/rncomposeworkbook/data/model/CreatePostRequest.kt`**

```kotlin
package com.example.rncomposeworkbook.data.model

import kotlinx.serialization.Serializable

@Serializable
data class CreatePostRequest(
    val title: String,
    val body: String,
    val userId: Int = 1
)
```

**`app/src/main/java/com/example/rncomposeworkbook/data/remote/PostsApiService.kt`** — add:

```kotlin
import com.example.rncomposeworkbook.data.model.CreatePostRequest
import retrofit2.http.Body
import retrofit2.http.POST

@POST("posts")
suspend fun createPost(@Body request: CreatePostRequest): Post
```

**`app/src/main/java/com/example/rncomposeworkbook/data/repository/PostsRepository.kt`** — add:

```kotlin
import com.example.rncomposeworkbook.data.model.CreatePostRequest

suspend fun createPost(title: String, body: String): Post
```

**Implementation:**

```kotlin
override suspend fun createPost(title: String, body: String): Post {
    return api.createPost(CreatePostRequest(title = title, body = body))
}
```

**`app/src/main/java/com/example/rncomposeworkbook/ui/posts/CreatePostViewModel.kt`**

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

sealed class CreatePostState {
    data object Idle : CreatePostState()
    data object Submitting : CreatePostState()
    data class Success(val post: Post) : CreatePostState()
    data class Error(val message: String) : CreatePostState()
}

class CreatePostViewModel(
    private val repository: PostsRepositoryImpl = PostsRepositoryImpl()
) : ViewModel() {

    private val _state = MutableStateFlow<CreatePostState>(CreatePostState.Idle)
    val state: StateFlow<CreatePostState> = _state.asStateFlow()

    fun submit(title: String, body: String) {
        if (title.isBlank() || body.isBlank()) {
            _state.value = CreatePostState.Error("Title and body required")
            return
        }
        viewModelScope.launch {
            _state.value = CreatePostState.Submitting
            runCatching {
                repository.createPost(title, body)
            }.onSuccess { post ->
                _state.value = CreatePostState.Success(post)
            }.onFailure { e ->
                _state.value = CreatePostState.Error(e.message ?: "POST failed")
            }
        }
    }
}
```

**`app/src/main/java/com/example/rncomposeworkbook/ui/posts/CreatePostScreen.kt`**

```kotlin
package com.example.rncomposeworkbook.ui.posts

import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Button
import androidx.compose.material3.CircularProgressIndicator
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.collectAsState
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.lifecycle.viewmodel.compose.viewModel

@Composable
fun CreatePostScreen(viewModel: CreatePostViewModel = viewModel()) {
    val state by viewModel.state.collectAsState()
    var title by remember { mutableStateOf("") }
    var body by remember { mutableStateOf("") }

    Column(Modifier.fillMaxSize().padding(16.dp)) {
        Text("Create Post (POST demo)")
        OutlinedTextField(value = title, onValueChange = { title = it }, label = { Text("Title") })
        OutlinedTextField(value = body, onValueChange = { body = it }, label = { Text("Body") })
        Button(
            onClick = { viewModel.submit(title, body) },
            enabled = state !is CreatePostState.Submitting
        ) {
            Text("Submit POST")
        }

        when (val s = state) {
            is CreatePostState.Submitting -> CircularProgressIndicator()
            is CreatePostState.Success -> Text("Created post id: ${s.post.id}")
            is CreatePostState.Error -> Text("Error: ${s.message}")
            else -> Unit
        }
    }
}
```

**`MainActivity.kt`:** `setContent { MaterialTheme { CreatePostScreen() } }`

## 8. How to Run

1. Run app, enter title/body, tap **Submit POST**.
2. Watch Logcat OkHttp logs for `POST https://jsonplaceholder.typicode.com/posts` with JSON body.

## 9. Expected Output

- **On screen:** `Created post id: 101` (JSONPlaceholder mock id).
- **In Logcat:** POST request body and 201/200 response with echoed JSON.

## 10. Practice Task

1. Clear form fields after successful submit.
2. Add `@PUT` update and `@DELETE` delete calls for practice (fake API still responds).
3. Disable submit button when fields are blank—mirror RN form validation patterns.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot form filled in and success message with created id.

Save as: `screenshots/09-networking/10-basic-post-request.png`

## 13. Common Mistakes

- **Including server-generated `id` in POST body** — use separate request DTO.
- **Forgetting `@Body` annotation** — Retrofit will not serialize the payload.
- **Submitting on every recomposition** — only call `submit` from button `onClick`.
- **Expecting persisted data** — JSONPlaceholder does not actually save posts.

## 14. Summary

POST with Retrofit = `@POST` + `@Body` + `suspend fun`. Pair with a small form in Compose and ViewModel state for submitting/success/error. The flow matches `axios.post` in RN: validate input, show loading, display result or error.
