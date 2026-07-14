# Feature Folder Structure

## 1. Goal

Organize code by **feature** (`posts`, `counter`, `settings`) instead of only by layer—mirroring RN folders like `features/posts/` with colocated screens, hooks, and API.

## 2. Why This Matters for React Native Developers

Layer-only packages (`all ViewModels together`) hide feature boundaries. Feature folders group everything for “Posts” in one place—easier navigation when switching from RN feature-based structure.

## 3. React Native Mental Model

```
features/
  posts/
    PostsScreen.tsx
    usePosts.ts
    postsApi.ts
```

## 4. Jetpack Compose Mental Model

```
feature/
  posts/
    PostsScreen.kt
    PostsViewModel.kt
    PostsScreenState.kt
    PostRow.kt
data/
  repository/
  remote/
  model/
```

Shared data layers stay central; UI per feature nests under `feature/`.

## 5. React Native vs Jetpack Compose Comparison

| RN | Compose workbook |
|----|------------------|
| `features/posts/` | `feature/posts/` |
| Colocated hook | Colocated ViewModel |
| Shared `api/client` | Shared `data/remote` |
| Barrel `index.ts` | Package-level visibility |

## 6. Code Practice Setup

1. Move `ui/posts/*` → `feature/posts/`.
2. Keep `data/*` shared across features.
3. Update imports in `MainActivity`.

## 7. Copy-Paste Working Code

**Target structure:**

```
com.example.rncomposeworkbook/
  feature/
    posts/
      PostsScreen.kt
      PostsViewModel.kt
      PostsScreenState.kt
      PostRow.kt
      CreatePostScreen.kt
    counter/
      CounterScreen.kt
      CounterViewModel.kt
  data/
    model/
    remote/
    repository/
  di/
  MainActivity.kt
```

**`MainActivity.kt`:**

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.material3.MaterialTheme
import com.example.rncomposeworkbook.feature.posts.PostsScreen

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                PostsScreen()
            }
        }
    }
}
```

**Package declaration example (`feature/posts/PostsScreen.kt`):**

```kotlin
package com.example.rncomposeworkbook.feature.posts
```

## 8. How to Run

Refactor packages using Android Studio **Refactor → Move**. Run app; behavior unchanged.

## 9. Expected Output

Project tree shows `feature/posts/`; app still displays posts list.

## 10. Practice Task

1. Create `feature/settings/` with a placeholder settings screen.
2. Add README comment in each feature package listing its files (in practice log, not repo README).
3. Compare to your RN repo’s folder conventions.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot Android Studio Project view with `feature/posts` expanded.

Save as: `screenshots/10-architecture/10-feature-folder-structure.png`

## 13. Common Mistakes

- **Duplicating `Post` model per feature** — share `data/model`.
- **Feature folder importing another feature’s internals** — use shared domain or navigation contracts.
- **Flat `ui/` package forever** — becomes hard to navigate at 20+ screens.
- **Moving Retrofit interfaces into feature** — keep network definitions in `data/remote` unless truly private.

## 14. Summary

Feature folders colocate screen-specific ViewModels and composables; shared data/DI stay in `data/` and `di/`. Matches RN `features/` organization and scales cleaner than layer-only trees as the workbook project grows.
