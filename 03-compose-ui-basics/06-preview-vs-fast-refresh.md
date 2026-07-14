# Preview vs Fast Refresh

## 1. Goal

Learn how Compose `@Preview` annotations let you see UI changes instantly in Android Studio—similar to React Native's Fast Refresh—without running the full app on a device.

## 2. Why This Matters for React Native Developers

Fast Refresh is one of RN's best developer experiences: edit a component, see it update immediately. Compose offers `@Preview` for the same workflow during UI development, plus interactive preview mode in recent Android Studio versions.

## 3. React Native Mental Model

```tsx
// Edit this component, save, and Fast Refresh updates the simulator instantly.
function Badge({ label }: { label: string }) {
  return (
    <View style={{ backgroundColor: "#6200EE", padding: 8, borderRadius: 4 }}>
      <Text style={{ color: "white" }}>{label}</Text>
    </View>
  );
}
```

Save the file → Metro rebundles → simulator hot-reloads. No full rebuild needed for most UI changes.

## 4. Jetpack Compose Mental Model

```kotlin
@Composable
fun Badge(label: String) {
    Surface(
        color = MaterialTheme.colorScheme.primary,
        shape = RoundedCornerShape(4.dp)
    ) {
        Text(
            text = label,
            modifier = Modifier.padding(horizontal = 8.dp, vertical = 4.dp),
            color = MaterialTheme.colorScheme.onPrimary
        )
    }
}

@Preview(showBackground = true, name = "Light Badge")
@Composable
private fun BadgePreview() {
    RNComposeWorkbookTheme {
        Badge(label = "New")
    }
}

@Preview(showBackground = true, name = "Dark Badge", uiMode = Configuration.UI_MODE_NIGHT_YES)
@Composable
private fun BadgeDarkPreview() {
    RNComposeWorkbookTheme {
        Badge(label = "New")
    }
}
```

Add `@Preview` to a composable wrapper, open Split/Design view, and see UI without deploying to a device.

## 5. React Native vs Jetpack Compose Comparison

| Feature | React Native Fast Refresh | Compose @Preview |
|---|---|---|
| Trigger | Save file (auto) | Save file → refresh preview panel |
| Runs full app | Yes (on device/simulator) | No (renders composable in isolation) |
| Multiple variants | Manual (change props) | Multiple `@Preview` functions |
| Dark mode preview | Change simulator setting | `uiMode = UI_MODE_NIGHT_YES` parameter |
| Interactive | Full app interaction | Interactive Preview (Android Studio) |
| Location | Device/simulator | Android Studio Design panel |
| State/lifecycle | Full app context | Limited (no real Activity) |

## 6. Code Practice Setup

- **File:** Replace entire `MainActivity.kt`.
- **Package:** `com.example.rncomposeworkbook`.
- **Action:** Paste Section 7, fix package/theme, then open **Split** or **Design** view to see previews. Also click **Run** to verify on device.

## 7. Copy-Paste Working Code

```kotlin
package com.example.rncomposeworkbook

import android.content.res.Configuration
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Surface
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    PreviewDemoScreen(
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@Composable
fun StatusBadge(label: String, modifier: Modifier = Modifier) {
    Surface(
        modifier = modifier,
        color = MaterialTheme.colorScheme.primary,
        shape = RoundedCornerShape(8.dp)
    ) {
        Text(
            text = label,
            modifier = Modifier.padding(horizontal = 12.dp, vertical = 6.dp),
            color = MaterialTheme.colorScheme.onPrimary,
            style = MaterialTheme.typography.labelLarge
        )
    }
}

@Composable
fun PreviewDemoScreen(modifier: Modifier = Modifier) {
    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp)
    ) {
        Text(
            text = "Preview vs Fast Refresh",
            style = MaterialTheme.typography.headlineSmall
        )
        Text(
            text = "Edit StatusBadge below, then check the @Preview panel in Android Studio.",
            style = MaterialTheme.typography.bodyMedium
        )
        StatusBadge(label = "Active")
        StatusBadge(label = "Pending")
        StatusBadge(label = "Done")
    }
}

@Preview(showBackground = true, name = "Light - Badges")
@Composable
private fun PreviewDemoLightPreview() {
    RNComposeWorkbookTheme {
        PreviewDemoScreen()
    }
}

@Preview(
    showBackground = true,
    name = "Dark - Badges",
    uiMode = Configuration.UI_MODE_NIGHT_YES
)
@Composable
private fun PreviewDemoDarkPreview() {
    RNComposeWorkbookTheme {
        PreviewDemoScreen()
    }
}

@Preview(showBackground = true, name = "Single Badge")
@Composable
private fun StatusBadgePreview() {
    RNComposeWorkbookTheme {
        StatusBadge(label = "Preview Me")
    }
}
```

## 8. How to Run

**On device:** Click **Run** as usual.

**Preview only:**
1. Open `MainActivity.kt` in Android Studio.
2. Switch to **Split** or **Design** view (top-right of editor).
3. Click the refresh icon in the preview panel after edits.
4. You should see three preview variants: Light, Dark, and Single Badge.

## 9. Expected Output

**Device:** A screen with a title, instructions, and three colored badge pills: Active, Pending, Done.

**Preview panel:** The same UI rendered in the IDE without deploying—plus a dark mode variant and an isolated single-badge preview.

## 10. Practice Task

Add a `@Preview` with `fontScale = 1.5f` to test larger text accessibility. Change one badge label in `StatusBadge` and confirm both the preview panel and device app update.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified code here.
```

### What I Changed

- 

## 12. Screenshot Proof

Screenshot of the Android Studio preview panel showing at least two preview variants (light and dark).

Suggested filename: `03-06-preview-vs-fast-refresh.png`

## 13. Common Mistakes

- **Preview composable not private:** Preview functions should be `private` and suffixed with `Preview`.
- **Forgetting theme wrapper:** Previews outside `RNComposeWorkbookTheme { }` look unstyled.
- **Preview can't access real Activity APIs:** Toasts, permissions, and navigation won't work in preview—only on device.
- **Not refreshing preview panel:** Unlike Fast Refresh, you may need to manually refresh after some changes.

## 14. Summary

Compose `@Preview` is the closest equivalent to React Native Fast Refresh for UI iteration. It renders composables in Android Studio without a full deploy, supports multiple variants (dark mode, font scale), and speeds up UI development significantly.
