# Null Safety vs Optional Values

## 1. Goal

Handle absent values in Kotlin using nullable types (`String?`), safe calls (`?.`), Elvis (`?:`), and explicit checks—without the TS confusion of both `null` and `undefined`.

## 2. Why This Matters for React Native Developers

APIs and async UI in RN often use `user?.name ?? 'Guest'`. Kotlin enforces nullability at **compile time**: non-null `String` cannot hold null. Compose models frequently use nullable fields (`errorMessage: String?`); mastering this prevents runtime NPEs and fixes half of beginner Kotlin errors.

## 3. React Native Mental Model

```typescript
type User = { nickname: string | null };

function label(user?: User): string {
  return user?.nickname ?? "Guest";
}

// strictNullChecks off (legacy) — avoid; Kotlin is always "on"
```

Optional chaining `?.` and nullish coalescing `??` are daily tools.

## 4. Jetpack Compose Mental Model

```kotlin
data class User(val nickname: String?)

fun label(user: User?): String {
    return user?.nickname ?: "Guest"
}

// Smart cast after check
fun labelStrict(user: User?): String {
    if (user == null) return "Guest"
    return user.nickname ?: "Guest"  // user smart-cast to User
}
```

- `String` — cannot be null
- `String?` — may be null
- Avoid `!!` unless you are certain (like telling TS `value!` non-null assertion)

## 5. React Native vs Jetpack Compose Comparison

| Pattern | TypeScript | Kotlin |
|---------|------------|--------|
| Nullable field | `string \| null` | `String?` |
| Optional param | `user?: User` | `user: User?` or default |
| Safe access | `user?.name` | `user?.name` |
| Fallback | `?? 'Guest'` | `?: "Guest"` |
| Non-null assert | `name!` | `name!!` (risky) |
| Filter nulls | `.filter(Boolean)` | `.filterNotNull()` |
| undefined | exists | **does not exist** |

## 6. Code Practice Setup

Workbook project; paste Section 7 `MainActivity`.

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

data class User(val nickname: String?)

fun displayName(user: User?): String = user?.nickname ?: "Guest"

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RnComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    NullSafetyScreen(Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
private fun NullSafetyScreen(modifier: Modifier = Modifier) {
    val cases = listOf(
        User("Sam"),
        User(null),
        null
    )
    Column(
        modifier = modifier.padding(24.dp).fillMaxSize(),
        verticalArrangement = Arrangement.spacedBy(10.dp)
    ) {
        Text("Null Safety", style = MaterialTheme.typography.headlineMedium)
        cases.forEachIndexed { index, user ->
            Text("Case ${index + 1}: ${displayName(user)}")
        }
        Text("?. and ?: mirror optional chaining + ??")
    }
}
```

## 8. How to Run

Run ▶; three cases should show Sam, Guest, Guest.

## 9. Expected Output

- **Case 1:** Sam
- **Case 2:** Guest (null nickname)
- **Case 3:** Guest (null user)
- Footer line explaining operators

## 10. Practice Task

1. Add `fun initials(user: User?): String` returning first letter of nickname or `"?"`.
2. Show initials for each case on a second line per case.
3. Try removing `?` from `User?` in `displayName` for `null` case—see compile error; revert.
4. Screenshot + paste in Section 11.

## 11. Practice Area

### My Practiced Code

```kotlin


```

### What I Changed

- 
- 
- 

## 12. Screenshot Proof

**Filename:** `01-kotlin-basics-for-react-native-devs-04-null-safety-vs-optional-values.png`

## 13. Common Mistakes

- **Using `!!` to silence compiler** — crashes if null; prefer `?:` fallback.
- **Passing null where `String` expected** — add `?` to type or provide default.
- **Mixing Java interop nulls** — platform types need explicit Kotlin types.
- **Forgetting `?.` on chained calls** — any link can short-circuit to null.
- **Thinking `undefined` is null** — uninitialized nullable must be null or assigned.

## 14. Summary

Kotlin null safety is TypeScript strict null checking with no `undefined`. Use `String?`, `?.`, and `?:` the same way you use optional chaining and `??` in RN—and let the compiler block null mistakes before Run.
