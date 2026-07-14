# ViewModel vs Custom Hook

## 1. Goal

Compare React Native custom hooks with Android `ViewModel`—what survives recomposition/rotation, where side effects live, and how to test state logic.

## 2. Why This Matters for React Native Developers

`usePosts()` and `PostsViewModel` solve the same problem: encapsulate loading logic away from JSX. ViewModels survive configuration changes (rotation) automatically; hooks re-run with components unless state is lifted. Understanding this prevents “why did my network call restart?” confusion.

## 3. React Native Mental Model

```javascript
function usePosts() {
  const [posts, setPosts] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    let cancelled = false;
    fetchPosts().then((data) => {
      if (!cancelled) setPosts(data);
    }).finally(() => setLoading(false));
    return () => { cancelled = true; };
  }, []);

  return { posts, loading, refetch: () => ... };
}
```

## 4. Jetpack Compose Mental Model

```kotlin
class PostsViewModel : ViewModel() {
    private val _uiState = MutableStateFlow(...)
    val uiState: StateFlow<...> = _uiState.asStateFlow()

    init { load() } // survives rotation

    fun load() { viewModelScope.launch { ... } }
}
```

`viewModel()` in Compose obtains the same instance across recompositions and configuration changes.

## 5. React Native vs Jetpack Compose Comparison

| Topic | Custom hook | ViewModel |
|-------|-------------|-----------|
| Lifecycle | Tied to component mount | `viewModelScope`, cleared in `onCleared()` |
| Rotation | Remount may refetch | Retains state |
| State API | Return object | `StateFlow` / `LiveData` |
| Testing | `@testing-library/react-hooks` | JVM unit tests with coroutines test |
| Injection | Import service module | Constructor injection / Hilt |

## 6. Code Practice Setup

1. Add `androidx.lifecycle:lifecycle-viewmodel-compose:2.8.7`.
2. Log ViewModel instance hash in `init` and composable `LaunchedEffect` to compare lifecycles.

## 7. Copy-Paste Working Code

**`app/src/main/java/com/example/rncomposeworkbook/ui/posts/PostsViewModel.kt`**

```kotlin
package com.example.rncomposeworkbook.ui.posts

import android.util.Log
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.example.rncomposeworkbook.data.repository.PostsRepositoryImpl
import com.example.rncomposeworkbook.ui.common.UiState
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.launch

private const val TAG = "PostsViewModel"

class PostsViewModel(
    private val repository: PostsRepositoryImpl = PostsRepositoryImpl()
) : ViewModel() {

    private val _uiState = MutableStateFlow<UiState<String>>(UiState.Loading)
    val uiState: StateFlow<UiState<String>> = _uiState.asStateFlow()

    init {
        Log.d(TAG, "ViewModel created: ${hashCode()}")
        loadSummary()
    }

    fun loadSummary() {
        viewModelScope.launch {
            _uiState.value = UiState.Loading
            runCatching {
                val count = repository.getPosts().size
                "Total posts from API: $count"
            }.onSuccess { _uiState.value = UiState.Success(it) }
                .onFailure { _uiState.value = UiState.Error(it.message ?: "Error") }
        }
    }

    override fun onCleared() {
        Log.d(TAG, "ViewModel cleared")
        super.onCleared()
    }
}
```

**`PostsScreen.kt`:**

```kotlin
@Composable
fun PostsScreen(viewModel: PostsViewModel = viewModel()) {
    val uiState by viewModel.uiState.collectAsState()

    LaunchedEffect(Unit) {
        Log.d("PostsScreen", "Composable launched")
    }

    Column(Modifier.padding(16.dp)) {
        Text("ViewModel vs Hook Demo")
        when (val s = uiState) {
            is UiState.Loading -> CircularProgressIndicator()
            is UiState.Success -> Text(s.data)
            is UiState.Error -> Text(s.message)
        }
        Button(onClick = { viewModel.loadSummary() }) { Text("Reload") }
    }
}
```

## 8. How to Run

1. Run app; note `ViewModel created` log once.
2. Rotate emulator—ViewModel hash should stay the same; composable may relaunch.
3. Compare to RN: rotating often remounts unless you use persisted query cache.

## 9. Expected Output

- Logcat: one `ViewModel created` per process, `Total posts from API: 100`.
- Rotation does not re-trigger `init` unless process death.

## 10. Practice Task

1. Add counter in ViewModel incremented on reload; show in UI.
2. Document in practice log how you would cancel fetch in RN vs `viewModelScope` auto-cancel.
3. Split “hook-like” API: `val state` + `fun reload()` mirroring hook return shape.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot UI + Logcat showing same ViewModel hash after rotation.

Save as: `screenshots/10-architecture/03-viewmodel-vs-hook.png`

## 13. Common Mistakes

- **Creating ViewModel with `ViewModel()` manually in composable** — use `viewModel()` delegate.
- **Using `remember { ViewModel() }`** — breaks lifecycle; not rotation-safe.
- **Duplicating hook cleanup logic** — `viewModelScope` cancels when ViewModel clears.
- **Putting UI strings in ViewModel** — okay for demos; use resources for production i18n.

## 14. Summary

Custom hooks ≈ ViewModels for stateful screen logic. ViewModels add rotation survival and structured coroutine scopes. Compose collects `StateFlow` like a hook return value bound to UI—`collectAsState()` is your bridge.
