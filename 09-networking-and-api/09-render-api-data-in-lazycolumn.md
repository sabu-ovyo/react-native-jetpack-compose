# Render API Data in LazyColumn

## 1. Goal

Display a list of posts from JSONPlaceholder in `LazyColumn`—the Compose equivalent of rendering API data in `FlatList`.

## 2. Why This Matters for React Native Developers

Most RN data screens use `FlatList` with `data`, `keyExtractor`, and `renderItem`. In Compose, `LazyColumn` + `items()` fills the same role with better integration into declarative UI and `UiState` from the previous lesson.

## 3. React Native Mental Model

```javascript
<FlatList
  data={posts}
  keyExtractor={(item) => String(item.id)}
  renderItem={({ item }) => <PostRow post={item} />}
  ListEmptyComponent={<EmptyView />}
  refreshing={loading}
  onRefresh={refetch}
/>
```

## 4. Jetpack Compose Mental Model

```kotlin
LazyColumn {
    items(posts, key = { it.id }) { post ->
        PostRow(post = post)
    }
}
```

Pair with `UiState` to show loading/error outside or inside the list area.

## 5. React Native vs Jetpack Compose Comparison

| Feature | FlatList | LazyColumn |
|---------|----------|------------|
| Virtualization | Built-in | Built-in |
| Keys | `keyExtractor` | `key` param in `items()` |
| Pull to refresh | `RefreshControl` | `pullRefresh` modifier (Material) |
| Empty state | `ListEmptyComponent` | Conditional UI before LazyColumn |
| Item layout | `renderItem` | Composable lambda |
| Dividers | `ItemSeparatorComponent` | `Divider` in item or `itemsIndexed` |

## 6. Code Practice Setup

1. Reuse `PostsViewModel`, `UiState`, and repository from lessons 07–08.
2. Create `PostRow` composable in `ui/posts`.
3. Ensure `INTERNET` permission remains in manifest.

## 7. Copy-Paste Working Code

**`app/src/main/java/com/example/rncomposeworkbook/ui/posts/PostRow.kt`**

```kotlin
package com.example.rncomposeworkbook.ui.posts

import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Card
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.data.model.Post

@Composable
fun PostRow(post: Post, modifier: Modifier = Modifier) {
    Card(modifier = modifier.fillMaxWidth().padding(vertical = 4.dp)) {
        Column(Modifier.padding(12.dp)) {
            Text(
                text = post.title,
                style = MaterialTheme.typography.titleMedium,
                maxLines = 2,
                overflow = TextOverflow.Ellipsis
            )
            Text(
                text = post.body,
                style = MaterialTheme.typography.bodySmall,
                maxLines = 2,
                overflow = TextOverflow.Ellipsis
            )
        }
    }
}
```

**`app/src/main/java/com/example/rncomposeworkbook/ui/posts/PostsScreen.kt`** — full list version:

```kotlin
package com.example.rncomposeworkbook.ui.posts

import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.CircularProgressIndicator
import androidx.compose.material3.ExperimentalMaterial3Api
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.material3.TopAppBar
import androidx.compose.material3.pulltorefresh.PullToRefreshBox
import androidx.compose.runtime.Composable
import androidx.compose.runtime.collectAsState
import androidx.compose.runtime.getValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.lifecycle.viewmodel.compose.viewModel
import com.example.rncomposeworkbook.ui.common.UiState

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun PostsScreen(viewModel: PostsViewModel = viewModel()) {
    val uiState by viewModel.uiState.collectAsState()
    val isLoading = uiState is UiState.Loading

    Scaffold(
        topBar = { TopAppBar(title = { Text("Posts") }) }
    ) { padding ->
        PullToRefreshBox(
            isRefreshing = isLoading,
            onRefresh = { viewModel.refresh() },
            modifier = Modifier.fillMaxSize().padding(padding)
        ) {
            when (val state = uiState) {
                is UiState.Loading -> {
                    Box(Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
                        CircularProgressIndicator()
                    }
                }
                is UiState.Error -> {
                    Box(Modifier.fillMaxSize().padding(16.dp), contentAlignment = Alignment.Center) {
                        Text("Error: ${state.message}", color = MaterialTheme.colorScheme.error)
                    }
                }
                is UiState.Success -> {
                    LazyColumn(Modifier.fillMaxSize().padding(horizontal = 16.dp)) {
                        items(state.data, key = { it.id }) { post ->
                            PostRow(post = post)
                        }
                    }
                }
            }
        }
    }
}
```

**Update `PostsViewModel` to load more posts:**

```kotlin
repository.getPosts() // remove .take(10) for full list, or .take(20) for practice
```

## 8. How to Run

1. Run the app on emulator with internet.
2. Scroll the list—only visible rows compose.
3. Pull down to refresh (Material3 pull-to-refresh).

## 9. Expected Output

Scrollable list of post cards with title and body preview. Pull-to-refresh shows indicator and reloads data.

## 10. Practice Task

1. Add `contentType` or section headers every 10 items using `itemsIndexed`.
2. Navigate to a detail screen on row tap (preview of navigation + API).
3. Compare scroll performance with a regular `Column` (do not ship—just observe jank).

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot scrolled list showing multiple `PostRow` cards.

Save as: `screenshots/09-networking/09-lazycolumn-api-data.png`

## 13. Common Mistakes

- **Missing `key`** — causes scroll jump and recomposition bugs.
- **Putting hundreds of rows in `Column`** — use `LazyColumn` for API lists.
- **Calling API inside `items {}` block** — fetch in ViewModel, not per row.
- **Not handling error/loading** — empty LazyColumn with no feedback confuses users.

## 14. Summary

API + list UI in Compose = `ViewModel` state + `LazyColumn` + `items(keys)`. It maps directly from RN `FlatList` patterns. Keep networking in the repository, states in sealed classes, and rows in small composables like `PostRow`.
