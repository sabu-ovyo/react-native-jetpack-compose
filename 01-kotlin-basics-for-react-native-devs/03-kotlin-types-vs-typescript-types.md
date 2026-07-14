# Kotlin Types vs TypeScript Types

## 1. Goal

Read and write common Kotlin types (`String`, `Int`, `Boolean`, `List`, `Map`, function types) and connect them to TypeScript equivalents you already use in React Native props and API models.

## 2. Why This Matters for React Native Developers

Compose APIs surface Kotlin types everywhere: `Modifier`, lambdas `(Int) -> Unit`, `List<String>`. TS uses lowercase `string` and structural typing; Kotlin uses **capitalized** types and stricter class boundaries. Getting types right early prevents mysterious compiler errors in later UI lessons.

## 3. React Native Mental Model

```typescript
type Props = {
  title: string;
  count: number;
  enabled: boolean;
  tags: string[];
  onPress: () => void;
};

const ids: Array<number> = [1, 2, 3];
const map: Record<string, string> = { a: "1" };
```

TS also has `any`, `unknown`, union types—Kotlin handles unions differently (sealed classes later).

## 4. Jetpack Compose Mental Model

```kotlin
data class Props(
    val title: String,
    val count: Int,
    val enabled: Boolean,
    val tags: List<String>,
    val onPress: () -> Unit
)

val ids: List<Int> = listOf(1, 2, 3)
val map: Map<String, String> = mapOf("a" to "1")
```

- Primitives are `Int`, `Long`, `Float`, `Double`, `Boolean`, `String`
- Function types: `(String) -> Int`
- Collections are interfaces (`List`, `Set`, `Map`); prefer read-only `List` in APIs

## 5. React Native vs Jetpack Compose Comparison

| TS | Kotlin | Notes |
|----|--------|-------|
| `string` | `String` | Capital S |
| `number` | `Int` / `Double` | Pick explicit width |
| `boolean` | `Boolean` | |
| `string[]` | `List<String>` | `listOf("a")` |
| `Record<K,V>` | `Map<K,V>` | `mapOf(k to v)` |
| `() => void` | `() -> Unit` | `Unit` = no meaningful return |
| `(x: T) => R` | `(T) -> R` | |
| `any` | avoid; `Any` exists | |
| Union `A \| B` | sealed class / enum | Lesson 07 |
| Optional prop `?` | default args or nullable `String?` | Lesson 04 |

## 6. Code Practice Setup

Single workbook project; Section 7 `MainActivity` only.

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

data class TypeSample(
    val title: String,
    val count: Int,
    val enabled: Boolean,
    val tags: List<String>
)

fun formatTags(tags: List<String>): String = tags.joinToString(", ")

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RnComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    TypesScreen(Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
private fun TypesScreen(modifier: Modifier = Modifier) {
    val sample = TypeSample(
        title = "Kotlin Types",
        count = 42,
        enabled = true,
        tags = listOf("rn", "compose", "kotlin")
    )
    Column(
        modifier = modifier.padding(24.dp).fillMaxSize(),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        Text(sample.title, style = MaterialTheme.typography.headlineMedium)
        Text("count: Int = ${sample.count}")
        Text("enabled: Boolean = ${sample.enabled}")
        Text("tags: List<String> = ${formatTags(sample.tags)}")
        Text("formatter: (List<String>) -> String")
    }
}
```

## 8. How to Run

Standard Run ▶ after paste.

## 9. Expected Output

Four typed fields rendered as human-readable lines; tags joined with commas.

## 10. Practice Task

1. Add `rating: Double` to `TypeSample` and display it.
2. Write `fun doubleCount(n: Int): Int = n * 2` and show `doubleCount(sample.count)`.
3. Change `tags` to use `listOf("tsx", "kt")` with your own third tag.
4. Screenshot + Section 11 paste.

## 11. Practice Area

### My Practiced Code

```kotlin


```

### What I Changed

- 
- 
- 

## 12. Screenshot Proof

**Filename:** `01-kotlin-basics-for-react-native-devs-03-kotlin-types-vs-typescript-types.png`

## 13. Common Mistakes

- **Lowercase `string` in Kotlin** — compile error; use `String`.
- **Using Java arrays `Array<String>` in UI code** — prefer `List<String>`.
- **Wrong lambda return** — last expression is return value; `Unit` for void-like.
- **Mutable list everywhere** — expose `List` unless mutation required.
- **Assuming TS number for money** — use `Double`/`BigDecimal` consciously.

## 14. Summary

Kotlin types are explicit and capitalized; collections and function types mirror TS generics with different syntax. `data class` + `List` + `() -> Unit` covers most Compose props you will declare before you touch modifiers and state lessons.
