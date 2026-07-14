# Preview Errors

## 1. Goal

Fix **@Preview** compilation and rendering failures—missing theme, ViewModel in preview, network in preview—compared to React Native Storybook / component previews.

## 2. Why This Matters for React Native Developers

RN Fast Refresh shows components instantly; Compose **Preview** renders in IDE without full app run. Previews fail if you call Hilt ViewModels, hit network, or lack MaterialTheme—similar to rendering a component outside Navigation/Theme providers.

## 3. React Native Mental Model

```javascript
// Storybook story needs decorators
export default {
  decorators: [(Story) => <ThemeProvider><Story /></ThemeProvider>],
};
```

## 4. Jetpack Compose Mental Model

```kotlin
@Preview(showBackground = true)
@Composable
fun PostRowPreview() {
    MaterialTheme {
        PostRow(post = Post(1, 1, "Preview title", "Body"))
    }
}
```

Pass fake data; never call `viewModel()` in preview without fake factory.

## 5. React Native vs Jetpack Compose Comparison

| RN | Compose Preview |
|----|-----------------|
| Storybook | `@Preview` functions |
| Decorators | Wrap with `MaterialTheme` |
| Mock fetch | Fake data parameters |
| Fast Refresh | Live Edit / recomposition preview |

## 6. Code Practice Setup

Ensure Compose UI tooling dependency:

```kotlin
debugImplementation("androidx.compose.ui:ui-tooling")
implementation("androidx.compose.ui:ui-tooling-preview")
```

## 7. Copy-Paste Working Code

**`app/src/main/java/com/example/rncomposeworkbook/feature/posts/PostRowPreview.kt`**

```kotlin
package com.example.rncomposeworkbook.feature.posts

import androidx.compose.material3.MaterialTheme
import androidx.compose.runtime.Composable
import androidx.compose.ui.tooling.preview.Preview
import com.example.rncomposeworkbook.data.model.Post

@Preview(showBackground = true, name = "Post row — light")
@Composable
fun PostRowPreview() {
    MaterialTheme {
        PostRow(
            post = Post(
                userId = 1,
                id = 1,
                title = "Preview: Compose vs RN",
                body = "Fake data — no network in @Preview"
            )
        )
    }
}

@Preview(showBackground = true, name = "Post row — long title")
@Composable
fun PostRowLongPreview() {
    MaterialTheme {
        PostRow(
            post = Post(
                userId = 1,
                id = 2,
                title = "A very long title that should ellipsize in the preview panel nicely",
                body = "Body text"
            )
        )
    }
}
```

**WRONG pattern (causes preview error):**

```kotlin
@Preview
@Composable
fun BrokenPreview() {
    PostsScreen() // needs ViewModel + Hilt + network
}
```

**Fix:** preview leaf composables with fake params, or `PostsScreen` with `viewModel = FakePostsViewModel()`.

## 8. How to Run

Open `PostRowPreview.kt` → click **Split / Design** → enable preview panel → **Build & Refresh**.

## 9. Expected Output

IDE panel shows `PostRow` cards without running emulator.

## 10. Practice Task

1. Fix a broken preview in your project by removing `hiltViewModel()` call.
2. Add `@PreviewParameter` provider for list variants.
3. Compare Storybook workflow to Compose Preview in practice log.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot Android Studio Preview panel rendering PostRow.

Save as: `screenshots/12-debugging/08-preview-errors.png`

## 13. Common Mistakes

- **Preview calling real Retrofit** — use fake models.
- **Missing MaterialTheme** — unstyled or crash preview.
- **Preview in release variant without tooling dep** — debug-only tooling.
- **Same name multiple previews without `name=`** — confusing panel labels.

## 14. Summary

Compose Preview needs self-contained composables with fake data and theme wrapper—like Storybook decorators. Do not preview full screens wired to Hilt/network without fakes. Fix preview errors by peeling UI leaf components out of the dependency graph.
