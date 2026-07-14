# Common Kotlin Errors

## 1. Goal

Recognize frequent Kotlin compile errors RN developers hit—null safety, val/var, suspend context, smart casts—and fix them using Logcat/compiler messages plus small `MainActivity` demos that trigger and resolve issues.

## 2. Why This Matters for React Native Developers

TypeScript errors feel familiar; Kotlin adds nullability, `val` immutability, and coroutine rules. Compiler errors like “Only safe (?.) or non-null asserted (!!.) calls” map to TS strict null checks but with different syntax.

## 3. React Native Mental Model

```typescript
// TS might warn: Object is possibly 'undefined'
user.name.toUpperCase();
```

## 4. Jetpack Compose Mental Model

```kotlin
// Error: only safe (?.) or non-null asserted (!!.) calls
user.name.uppercase()

// Fix:
user.name?.uppercase() ?: "Unknown"
```

## 5. React Native vs Jetpack Compose Comparison

| Error feel | TypeScript | Kotlin |
|------------|------------|--------|
| Nullable | `strictNullChecks` | built-in platform types |
| Reassign const | TS error | `val` vs `var` |
| Async misuse | await outside async | suspend outside coroutine |
| Type mismatch | compile error | compile error + smart cast limits |

## 6. Code Practice Setup

Study compiler errors in Android Studio **Build** window. Optional demo composable documents fixes—not broken code on disk in workbook repo.

## 7. Copy-Paste Working Code

**`MainActivity.kt`** — demonstrates correct patterns (comment shows wrong variants):

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import android.util.Log
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch

private const val TAG = "KotlinErrorsDemo"

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                KotlinErrorsDemo()
            }
        }
        demonstrateFixes()
    }

    private fun demonstrateFixes() {
        // WRONG: val x = 1; x = 2  → Val cannot be reassigned
        var count = 0
        count += 1

        val nullableName: String? = "Alex"
        // WRONG: nullableName.length
        val safeLen = nullableName?.length ?: 0
        Log.d(TAG, "Safe length: $safeLen")

        // WRONG: calling suspend from here without coroutine
        CoroutineScope(Dispatchers.Main).launch {
            val result = fakeSuspendFetch()
            Log.d(TAG, "Suspend result: $result")
        }
    }

    private suspend fun fakeSuspendFetch(): String {
        return "ok"
    }
}

@Composable
fun KotlinErrorsDemo() {
    Column(Modifier.padding(24.dp)) {
        Text("Common Kotlin Errors — see Logcat tag KotlinErrorsDemo")
        Text("Open Build Output when practice code fails to compile.")
    }
}
```

**Quick reference table (for practice notes):**

| Compiler message | Typical fix |
|------------------|-------------|
| Val cannot be reassigned | Use `var` or new variable |
| Suspend function should be called only from a coroutine | Wrap in `launch` / `async` |
| Smart cast impossible | Copy to local val or `?.let` |
| Type mismatch: inferred Unit but String was expected | Missing `return` in lambda |

## 8. How to Run

Run app—Logcat shows safe patterns. In practice area, intentionally paste broken snippets, fix, and rebuild.

## 9. Expected Output

Logcat: `Safe length: 4`, `Suspend result: ok`. Build succeeds with demo file.

## 10. Practice Task

1. Paste three compiler errors from your own practice into section 11 and document fixes.
2. Convert a TS optional chain to Kotlin `?.` / `?:` / `let`.
3. Explain `!!` and why workbook discourages it except demos.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot Build output showing a fixed error OR Logcat successful demo.

Save as: `screenshots/12-debugging/02-kotlin-errors.png`

## 13. Common Mistakes

- **Using `!!` to silence null errors** — crashes at runtime like TS non-null assertion abuse.
- **`var` everywhere** — prefer `val` like `const` in TS.
- **Blocking coroutine with Thread.sleep** — use `delay`.
- **Java-style getters** — use Kotlin properties.

## 14. Summary

Kotlin errors push null safety and coroutine discipline at compile time. RN devs should read Build output carefully, prefer safe calls over `!!`, and never call `suspend` outside coroutines—parallel to TS strict mode and async rules.
