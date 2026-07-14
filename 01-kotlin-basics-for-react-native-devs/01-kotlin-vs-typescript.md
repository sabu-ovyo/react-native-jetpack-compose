# Kotlin vs TypeScript

## 1. Goal

See Kotlin as the language behind Compose—the same role TypeScript plays in React Native—and understand how syntax, nullability, and compilation differ so you stop treating Kotlin as “foreign Java.”

## 2. Why This Matters for React Native Developers

Most RN apps are TypeScript. Compose samples, APIs, and tooling are **Kotlin-first**. You will read `data class`, `val`, sealed types, and coroutines daily. Mapping TS concepts to Kotlin cuts weeks off the confusion curve and lets you focus on UI patterns instead of fighting `fun` vs `function`.

## 3. React Native Mental Model

TypeScript adds types to JavaScript; Metro still bundles to JS.

```typescript
type User = { id: string; name: string };

function greet(user: User): string {
  return `Hello, ${user.name}`;
}

const title: string = "RN App";
let count = 0;
```

- Structural typing (`{ name: string }` matches many shapes)
- `null` and `undefined` both exist
- Runtime is still JavaScript

## 4. Jetpack Compose Mental Model

Kotlin compiles to JVM bytecode on Android (or native via Kotlin/Native elsewhere—not your focus yet).

```kotlin
data class User(val id: String, val name: String)

fun greet(user: User): String = "Hello, ${user.name}"

val title: String = "Compose App"
var count = 0
```

- Nominal typing for classes; `data class` for DTOs
- **No `undefined`**—only `null`, and the type system forces you to handle it
- UI code is Kotlin calling `@Composable` functions

## 5. React Native vs Jetpack Compose Comparison

| Concept | TypeScript (RN) | Kotlin (Compose) |
|---------|-----------------|------------------|
| Language role | Typed JS for components + logic | Language for UI + logic + Android APIs |
| Entry syntax | `function` / `const fn =` | `fun` |
| Immutable binding | `const` | `val` |
| Mutable binding | `let` | `var` |
| Object shapes | `type` / `interface` | `data class` |
| Union results | `type Status = 'ok' \| 'err'` | `sealed class` |
| Async | `async/await` | `suspend` + coroutines |
| Null | `string \| null`, `?.` | `String?`, `?.`, `!!`, `?:` |
| Package imports | `import` from npm paths | `import` + `package` declaration |
| Build | Metro bundle | Gradle compile to DEX/APK |

## 6. Code Practice Setup

1. Open your workbook Compose project (`com.example.rncomposeworkbook` or your package).
2. Replace `MainActivity.kt` with Section 7 code.
3. No extra Gradle dependencies—stdlib only.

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

data class DevProfile(val name: String, val from: String)

fun greet(profile: DevProfile): String =
    "Hello, ${profile.name} (from ${profile.from})"

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RnComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    KotlinVsTypeScriptScreen(Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
private fun KotlinVsTypeScriptScreen(modifier: Modifier = Modifier) {
    val profile = DevProfile("Alex", "React Native")
    val lines = listOf(
        "Language: Kotlin (compiled)",
        "TS equivalent: typed logic in .tsx files",
        greet(profile),
        "fun greet() ≈ function greet()",
        "data class ≈ type/interface object"
    )
    Column(
        modifier = modifier.padding(24.dp).fillMaxSize(),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        Text("Kotlin vs TypeScript", style = MaterialTheme.typography.headlineMedium)
        lines.forEach { Text(it) }
    }
}
```

## 8. How to Run

Sync Gradle → select device → Run ▶. Same flow as course setup lessons.

## 9. Expected Output

Screen title **Kotlin vs TypeScript** with five lines including personalized greet using `DevProfile`. No crashes; Material 3 typography.

## 10. Practice Task

1. Change `DevProfile` to include `yearsRn: Int` and show it in `greet()`.
2. Add a `Text` line comparing `val` to `const` in your own words (one short sentence).
3. Run and screenshot.
4. Paste final code in Section 11.

## 11. Practice Area

### My Practiced Code

```kotlin


```

### What I Changed

- 
- 
- 

## 12. Screenshot Proof

**Filename:** `01-kotlin-basics-for-react-native-devs-01-kotlin-vs-typescript.png`

## 13. Common Mistakes

- **Searching for `function` keyword** — use `fun`.
- **Expecting `undefined`** — use `null` or optional types (`String?`).
- **Creating interfaces when `data class` suffices** — prefer `data class` for plain data in Compose apps.
- **Putting TS types in `.kt` files** — Kotlin has its own syntax; translate mentally.
- **Semicolon habit** — optional in Kotlin; consistency matters less than in JS.

## 14. Summary

Kotlin is to Compose what TypeScript is to RN: the typed language you write every day—but compiled, null-safe, and Android-native. `fun`, `val`/`var`, and `data class` are your first translation anchors; following lessons deepen each one.
