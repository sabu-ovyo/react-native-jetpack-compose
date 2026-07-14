# Reusable Composables

## 1. Goal

Practice extracting repeated UI into reusable composable functions—mirroring how you create shared React Native components—and compose them together into a complete screen.

## 2. Why This Matters for React Native Developers

DRY (Don't Repeat Yourself) applies equally in Compose. If you copy-paste the same JSX in React Native, you extract a component. The same rule applies: repeated Compose UI should become reusable composables with clear parameters.

## 3. React Native Mental Model

```tsx
function Avatar({ uri, size = 40 }: { uri: string; size?: number }) {
  return (
    <Image
      source={{ uri }}
      style={{ width: size, height: size, borderRadius: size / 2 }}
    />
  );
}

function ListItem({ name, role, avatarUri }: ListItemProps) {
  return (
    <View style={{ flexDirection: "row", alignItems: "center", gap: 12 }}>
      <Avatar uri={avatarUri} />
      <View>
        <Text style={{ fontWeight: "bold" }}>{name}</Text>
        <Text>{role}</Text>
      </View>
    </View>
  );
}
```

Small components compose into larger ones. Each level has a single responsibility.

## 4. Jetpack Compose Mental Model

```kotlin
@Composable
fun Avatar(uri: String, size: Dp = 40.dp) {
    AsyncImage(
        model = uri,
        contentDescription = "Avatar",
        modifier = Modifier
            .size(size)
            .clip(CircleShape)
    )
}

@Composable
fun TeamMemberRow(name: String, role: String, avatarUrl: String) {
    Row(
        verticalAlignment = Alignment.CenterVertically,
        horizontalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        Avatar(uri = avatarUrl)
        Column {
            Text(name, style = MaterialTheme.typography.titleMedium)
            Text(role, style = MaterialTheme.typography.bodySmall)
        }
    }
}
```

Composable functions nest inside other composables. Extract when a pattern repeats three or more times.

## 5. React Native vs Jetpack Compose Comparison

| Pattern | React Native | Jetpack Compose |
|---|---|---|
| Small reusable unit | `<Avatar />` component | `Avatar()` composable |
| Composition | Nest components in JSX | Call composables inside composables |
| Default props | TypeScript defaults | Kotlin default parameters |
| File organization | `components/Avatar.tsx` | `Avatar.kt` or same file for learning |
| Children slot | `{children}` or render prop | `@Composable () -> Unit` trailing lambda |
| List rendering | `.map()` in JSX | `forEach` or `LazyColumn` (later topic) |

## 6. Code Practice Setup

- **File:** Replace entire `MainActivity.kt`.
- **Package:** `com.example.rncomposeworkbook`.
- **Extra dependency:** Coil for avatar images:

```kotlin
implementation("io.coil-kt:coil-compose:2.6.0")
```

Sync Gradle, paste Section 7, click **Run**.

## 7. Copy-Paste Working Code

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.material3.HorizontalDivider
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.Dp
import androidx.compose.ui.unit.dp
import coil.compose.AsyncImage
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme

data class TeamMember(val name: String, val role: String, val avatarSeed: String)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    ReusableComposablesDemo(
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@Composable
fun Avatar(imageUrl: String, size: Dp = 48.dp, modifier: Modifier = Modifier) {
    AsyncImage(
        model = imageUrl,
        contentDescription = "Team member avatar",
        modifier = modifier
            .size(size)
            .clip(CircleShape)
    )
}

@Composable
fun TeamMemberRow(
    name: String,
    role: String,
    avatarUrl: String,
    modifier: Modifier = Modifier
) {
    Row(
        modifier = modifier
            .fillMaxWidth()
            .padding(vertical = 8.dp),
        verticalAlignment = Alignment.CenterVertically,
        horizontalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        Avatar(imageUrl = avatarUrl)
        Column {
            Text(name, style = MaterialTheme.typography.titleMedium)
            Text(
                role,
                style = MaterialTheme.typography.bodySmall,
                color = MaterialTheme.colorScheme.onSurfaceVariant
            )
        }
    }
}

@Composable
fun ReusableComposablesDemo(modifier: Modifier = Modifier) {
    val team = listOf(
        TeamMember("Alex Chen", "React Native Lead", "alex"),
        TeamMember("Sam Rivera", "Compose Learner", "sam"),
        TeamMember("Jordan Lee", "Android Engineer", "jordan"),
        TeamMember("Taylor Kim", "UI Designer", "taylor")
    )

    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        Text(
            text = "Reusable Composables",
            style = MaterialTheme.typography.headlineSmall
        )
        Text(
            text = "Avatar and TeamMemberRow are extracted — used 4 times below.",
            style = MaterialTheme.typography.bodyMedium
        )
        HorizontalDivider(modifier = Modifier.padding(vertical = 8.dp))
        team.forEach { member ->
            TeamMemberRow(
                name = member.name,
                role = member.role,
                avatarUrl = "https://picsum.photos/seed/${member.avatarSeed}/100"
            )
        }
    }
}

@Preview(showBackground = true)
@Composable
private fun ReusableComposablesDemoPreview() {
    RNComposeWorkbookTheme {
        ReusableComposablesDemo()
    }
}
```

## 8. How to Run

1. Add Coil dependency and sync Gradle.
2. Replace `MainActivity.kt`, fix package/theme.
3. Run on emulator or device.

## 9. Expected Output

A team list screen with four rows. Each row shows a circular avatar, name, and role separated by dividers. All rows use the same `Avatar` and `TeamMemberRow` composables.

## 10. Practice Task

Extract a `SectionHeader(title: String)` composable and use it above the team list. Add an online status dot to `Avatar` via a new `isOnline: Boolean = false` parameter—a small green circle overlay using `Box`.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified code here.
```

### What I Changed

- 

## 12. Screenshot Proof

Screenshot showing the team list with avatars and names.

Suggested filename: `03-09-reusable-composables.png`

## 13. Common Mistakes

- **Over-extracting too early:** Wait until a pattern repeats before extracting.
- **God composables:** One composable doing layout, data fetching, and styling—split responsibilities.
- **Hardcoding data inside reusable composables:** Pass data as parameters; keep composables pure.
- **Forgetting `contentDescription` on Avatar:** Accessibility matters in reusable components.

## 14. Summary

Reusable composables are Compose's equivalent of shared React Native components. Extract repeated UI into small, parameterized functions and compose them into larger screens. The extraction mindset and composition patterns transfer directly from React.
