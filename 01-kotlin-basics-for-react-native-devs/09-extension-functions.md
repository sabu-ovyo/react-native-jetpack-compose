# Extension Functions

## 1. Goal

Add Kotlin extension functions to types you do not own—formatting strings, helper modifiers on domain types—and relate them to TypeScript module augmentation / standalone utility functions in React Native.

## 2. Why This Matters for React Native Developers

RN codebases accumulate `utils/formatDate.ts` and call `formatDate(x)`. Kotlin often uses **`fun String.formatAsTitle()`** style for readability at call sites. Compose codebases use extensions on `Modifier`, `String`, and DTOs; understanding extensions prevents “why is this function floating with a receiver?” confusion.

## 3. React Native Mental Model

```typescript
// utils/string.ts
export function truncate(text: string, max: number): string {
  return text.length > max ? text.slice(0, max) + "…" : text;
}

truncate(title, 20);

// Or prototype (rare in RN)
// String.prototype.truncate = ...
```

Utilities are usually **standalone functions** imported where needed.

## 4. Jetpack Compose Mental Model

```kotlin
fun String.truncate(max: Int): String =
    if (length > max) take(max) + "…" else this

val label = title.truncate(20)

// Receiver type is extended in place (compile-time sugar)
```

Extensions do not modify the original class at runtime—they desugar to static helpers with receiver.

## 5. React Native vs Jetpack Compose Comparison

| Approach | React Native (TS) | Kotlin extensions |
|----------|-------------------|-------------------|
| String helper | `truncate(s, n)` | `s.truncate(n)` |
| Organization | `utils/` imports | same file or `StringExt.kt` |
| Chaining | nested calls | fluent `s.trim().truncate(10)` |
| Type safety | same | same |
| Modifier helpers | StyleSheet helpers | `fun Modifier.paddingX()` patterns later |
| "Monkey patch" | avoid | extensions are idiomatic |

## 6. Code Practice Setup

Workbook project; Section 7.

## 7. Copy-Paste Working Code

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RnComposeWorkbookTheme

fun String.truncate(max: Int): String =
    if (length <= max) this else take(max) + "…"

fun String.toBadgeLabel(): String = "[${uppercase()}]"

data class Course(val title: String)

fun Course.displayTitle(): String = title.truncate(18).toBadgeLabel()

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RnComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    ExtensionFunctionsScreen(Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
private fun ExtensionFunctionsScreen(modifier: Modifier = Modifier) {
    val longTitle = "React Native to Jetpack Compose Workbook"
    val course = Course(longTitle)
    Column(
        modifier = modifier.padding(24.dp).fillMaxSize(),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        Text("Extension Functions", style = MaterialTheme.typography.headlineMedium)
        Text("truncate: ${longTitle.truncate(24)}")
        Text("badge: ${"rn dev".toBadgeLabel()}")
        Text("course: ${course.displayTitle()}")
    }
}
```

## 8. How to Run

Run ▶; see truncated string, badge, and course display.

## 9. Expected Output

Three lines showing progressively composed extension usage; long title ends with `…` when truncated.

## 10. Practice Task

1. Add `fun Int.pluralize(word: String): String` returning `"$this $word"` or `"$this ${word}s"` if `this != 1` (simple English).
2. Add `fun List<String>.bulletList(): String` joining with `\n• ` prefix.
3. Display a bullet list of two RN concepts on screen.
4. Screenshot; Section 11.

## 11. Practice Area

### My Practiced Code

```kotlin


```

### What I Changed

- 
- 
- 

## 12. Screenshot Proof

**Filename:** `01-kotlin-basics-for-react-native-devs-09-extension-functions.png`

## 13. Common Mistakes

- **Defining extension inside `@Composable` unnecessarily** — top-level is fine.
- **Name clashes** — import conflicts if two extensions same signature.
- **Expecting runtime monkey patch** — extensions are static; not JS prototype edit.
- **Extending everything** — use for true ergonomics, not one-liner obsession.
- **Nullable receiver** — `fun String?.orEmpty()` patterns need `?` on receiver.

## 14. Summary

Extensions are Kotlin’s fluent utility style—`text.truncate(10)` instead of `truncate(text, 10)`. You will see them on `Modifier` and domain types throughout Compose codebases; treat them like well-named TS helpers attached to the type for readability.
