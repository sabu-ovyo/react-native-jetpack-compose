# Error Handling Basics

## 1. Goal

Handle network failures gracefully: HTTP errors, timeouts, and parsing exceptions—translating low-level failures into user-friendly messages like you would in a React Native `catch` block.

## 2. Why This Matters for React Native Developers

Axios rejects on 4xx/5xx; `fetch` does not unless you check `response.ok`. Retrofit throws on failure by default for non-2xx responses. You must centralize error mapping so screens show consistent messages instead of raw exception text.

## 3. React Native Mental Model

```javascript
try {
  const res = await api.get('/posts');
} catch (error) {
  if (error.response?.status === 404) {
    setError('Not found');
  } else if (error.message === 'Network Error') {
    setError('Check your connection');
  } else {
    setError('Something went wrong');
  }
}
```

## 4. Jetpack Compose Mental Model

```kotlin
runCatching { repository.getPosts() }
    .onSuccess { ... }
    .onFailure { throwable ->
        val message = when (throwable) {
            is HttpException -> "Server error ${throwable.code()}"
            is IOException -> "Network unavailable"
            else -> "Unexpected error"
        }
    }
```

Map errors in the repository or a dedicated `ErrorMapper`.

## 5. React Native vs Jetpack Compose Comparison

| Error type | RN signal | Retrofit / OkHttp |
|------------|-----------|-------------------|
| No network | `Network Error` | `IOException` |
| HTTP 404/500 | `error.response.status` | `HttpException.code()` |
| Timeout | Axios timeout message | `SocketTimeoutException` |
| JSON parse | Manual / crash | `SerializationException` |
| User message | Set in `catch` | Map in repository/ViewModel |

## 6. Code Practice Setup

1. Add `implementation("com.squareup.retrofit2:retrofit:2.11.0")` (includes `HttpException`).
2. Create `NetworkErrorMapper` utility.
3. Update repository to return `Result<List<Post>>` or map errors before ViewModel.

## 7. Copy-Paste Working Code

**`app/src/main/java/com/example/rncomposeworkbook/data/remote/NetworkErrorMapper.kt`**

```kotlin
package com.example.rncomposeworkbook.data.remote

import kotlinx.serialization.SerializationException
import retrofit2.HttpException
import java.io.IOException
import java.net.SocketTimeoutException

fun Throwable.toUserMessage(): String = when (this) {
    is SocketTimeoutException -> "Request timed out. Try again."
    is IOException -> "Network unavailable. Check connection."
    is HttpException -> when (code()) {
        404 -> "Resource not found."
        in 500..599 -> "Server error ($code). Try later."
        else -> "Request failed ($code)."
    }
    is SerializationException -> "Could not read server response."
    else -> message ?: "Something went wrong."
}
```

**`app/src/main/java/com/example/rncomposeworkbook/data/repository/PostsRepository.kt`** — safe fetch:

```kotlin
import com.example.rncomposeworkbook.data.remote.toUserMessage

override suspend fun getPosts(): List<Post> {
    return try {
        api.getPosts()
    } catch (e: Exception) {
        throw Exception(e.toUserMessage(), e)
    }
}
```

**`app/src/main/java/com/example/rncomposeworkbook/data/remote/PostsApiService.kt`** — add bad endpoint for testing:

```kotlin
@GET("this-endpoint-does-not-exist")
suspend fun getBroken(): List<Post>
```

**`app/src/main/java/com/example/rncomposeworkbook/ui/posts/PostsViewModel.kt`** — demo error paths:

```kotlin
fun refresh() {
    viewModelScope.launch {
        _uiState.value = UiState.Loading
        runCatching { repository.getPosts().take(10) }
            .onSuccess { _uiState.value = UiState.Success(it) }
            .onFailure { e -> _uiState.value = UiState.Error(e.message ?: "Error") }
    }
}

fun simulate404() {
    viewModelScope.launch {
        _uiState.value = UiState.Loading
        runCatching { RetrofitClient.postsApi.getBroken() }
            .onSuccess { _uiState.value = UiState.Success(it) }
            .onFailure { e -> _uiState.value = UiState.Error(e.toUserMessage()) }
    }
}
```

**`PostsScreen.kt`** — add debug button:

```kotlin
Button(onClick = { viewModel.simulate404() }) {
    Text("Simulate 404")
}
```

## 8. How to Run

1. Normal refresh should still succeed.
2. Tap **Simulate 404** — see friendly `Resource not found.` message.
3. Enable airplane mode, refresh — see `Network unavailable.`

## 9. Expected Output

| Scenario | Message |
|----------|---------|
| Success | Post list |
| 404 endpoint | `Resource not found.` |
| Airplane mode | `Network unavailable. Check connection.` |

## 10. Practice Task

1. Use `Response<T>` instead of exceptions for one endpoint and map `response.isSuccessful`.
2. Log the full stack trace to Logcat while showing short text in UI.
3. Add retry with exponential backoff in repository (simple `delay` loop).

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot error UI for 404 and offline scenarios.

Save as: `screenshots/09-networking/11-error-handling.png`

## 13. Common Mistakes

- **Showing raw `HttpException` text to users** — map to friendly copy.
- **Swallowing exceptions without logging** — use Logcat in debug builds.
- **Treating all errors the same** — offline vs 401 vs 500 need different UX.
- **Checking `fetch.ok` mental model on Retrofit** — failures throw unless using `Response<T>`.

## 14. Summary

Network error handling in Compose apps belongs in repositories or mappers: catch `IOException`, `HttpException`, and parse errors; expose simple messages to ViewModels. Same goal as RN `catch` blocks—users see helpful text, developers see full traces in Logcat.
