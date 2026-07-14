# Clean Architecture: Simple Version

## 1. Goal

See a **pragmatic** clean architecture slice: UI → ViewModel → UseCase → Repository → Remote—without enterprise over-engineering, mapped from RN screen → hook → service layers.

## 2. Why This Matters for React Native Developers

“Clean architecture” sounds intimidating. The workbook version is what you already do in mature RN apps: keep UI dumb, business rules in named functions, API behind a service. Android adds explicit packages (`domain`, `data`, `feature`) and dependency direction pointing inward.

## 3. React Native Mental Model

```
Screen → usePosts hook → postsService → axios
```

Domain rules (filtering, validation) often live in hook or `utils/`.

## 4. Jetpack Compose Mental Model

```
feature/posts/PostsScreen
  → PostsViewModel
    → GetFilteredPostsUseCase (domain)
      → PostsRepository (data)
        → PostsApiService (remote)
```

**Dependency rule:** outer layers depend on inner abstractions, not vice versa.

## 5. React Native vs Jetpack Compose Comparison

| Clean layer | RN analogue | Android package |
|-------------|-------------|-----------------|
| Presentation | Screen + hook | `feature/*` + ViewModel |
| Domain | Business helpers | `domain/usecase` |
| Data | `api.ts`, AsyncStorage | `data/repository`, `data/remote` |

## 6. Code Practice Setup

1. Ensure packages exist: `feature`, `domain`, `data`, `di`.
2. ViewModel depends on use case only (not Retrofit).
3. Use case depends on repository interface.

## 7. Copy-Paste Working Code

**Dependency diagram (on-screen demo):**

**`feature/overview/CleanArchDemoScreen.kt`**

```kotlin
package com.example.rncomposeworkbook.feature.overview

import androidx.compose.foundation.layout.padding
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

@Composable
fun CleanArchDemoScreen() {
    Text(
        modifier = Modifier.padding(24.dp),
        text = """
        Simple Clean Architecture

        feature/posts (UI)
          ↓ events
        PostsViewModel
          ↓
        GetFilteredPostsUseCase (domain)
          ↓
        PostsRepository interface
          ↓
        PostsRepositoryImpl → PostsApiService

        Rule: domain never imports Retrofit or Compose.
        """.trimIndent(),
        style = MaterialTheme.typography.bodyLarge
    )
}
```

**`GetFilteredPostsUseCase.kt`** — domain stays framework-free:

```kotlin
class GetFilteredPostsUseCase(private val repository: PostsRepository) {
    suspend operator fun invoke(): List<Post> =
        repository.getPosts().filter { it.id % 2 == 0 }.take(8)
}
```

**`PostsViewModel`:**

```kotlin
@HiltViewModel
class PostsViewModel @Inject constructor(
    getFilteredPostsUseCase: GetFilteredPostsUseCase
) : ViewModel() {
    private val loadPosts = getFilteredPostsUseCase
    // refresh calls loadPosts()
}
```

Provide use case in Hilt module:

```kotlin
@Provides
fun provideGetFilteredPosts(repo: PostsRepository) =
    GetFilteredPostsUseCase(repo)
```

## 8. How to Run

Switch `MainActivity` between `CleanArchDemoScreen` and `PostsScreen` to read diagram, then run filtered posts (even ids only).

## 9. Expected Output

Eight posts with even `id` values; diagram explains layer flow.

## 10. Practice Task

1. Draw dependency arrows on paper; mark what would violate clean rules (e.g., API import in composable).
2. Move one business rule from ViewModel into use case.
3. Write one sentence: when **not** to add use cases (tiny screens).

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot diagram screen + filtered posts list.

Save as: `screenshots/10-architecture/11-clean-architecture.png`

## 13. Common Mistakes

- **Clean architecture as 20 modules for 3 screens** — start simple.
- **Domain models duplicating every DTO** — map only when API shape differs from UI needs.
- **Use case passing through with no logic** — skip until needed.
- **Retrofit in ViewModel** — breaks dependency direction.

## 14. Summary

Simple clean architecture = clear one-way dependencies: UI → ViewModel → use case → repository → API. Same separation good RN apps already use, with Kotlin packages and interfaces made explicit. Add complexity only when business rules or data sources multiply.
