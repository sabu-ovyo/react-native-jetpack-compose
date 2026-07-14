# Text, Button, Image vs React Native Components

## 1. Goal

Map React Native's core display components (`Text`, `Button`/`Pressable`, `Image`) to their Jetpack Compose Material 3 equivalents and build a small interactive screen.

## 2. Why This Matters for React Native Developers

Every RN screen uses `Text`, touchable elements, and images. Compose has direct analogues with different APIs. Knowing the mapping lets you rebuild familiar UI patterns quickly.

## 3. React Native Mental Model

```tsx
import { View, Text, Pressable, Image } from "react-native";

function ProfileCard() {
  return (
    <View style={{ alignItems: "center", padding: 16 }}>
      <Image
        source={{ uri: "https://picsum.photos/100" }}
        style={{ width: 80, height: 80, borderRadius: 40 }}
      />
      <Text style={{ fontSize: 18, fontWeight: "bold" }}>Jane Doe</Text>
      <Pressable onPress={() => alert("Followed!")}>
        <Text style={{ color: "blue" }}>Follow</Text>
      </Pressable>
    </View>
  );
}
```

## 4. Jetpack Compose Mental Model

```kotlin
@Composable
fun ProfileCard(onFollow: () -> Unit) {
    Column(horizontalAlignment = Alignment.CenterHorizontally) {
        AsyncImage(
            model = "https://picsum.photos/100",
            contentDescription = "Profile photo",
            modifier = Modifier
                .size(80.dp)
                .clip(CircleShape)
        )
        Text("Jane Doe", style = MaterialTheme.typography.titleMedium)
        Button(onClick = onFollow) {
            Text("Follow")
        }
    }
}
```

Compose uses `Text`, `Button` (or `TextButton`), and `AsyncImage`/`Image` with explicit `contentDescription` for accessibility.

## 5. React Native vs Jetpack Compose Comparison

| React Native | Jetpack Compose | Notes |
|---|---|---|
| `<Text>` | `Text()` | Compose `Text` uses `style = MaterialTheme.typography.*` |
| `<Button>` / `<Pressable>` | `Button()`, `TextButton()`, `OutlinedButton()` | Material 3 provides styled variants |
| `<Image source={...}>` | `Image(painter, ...)` or `AsyncImage(model, ...)` | Network images need Coil's `AsyncImage` |
| `onPress` | `onClick` | Lambda instead of callback prop name |
| `style={{ fontSize: 18 }}` | `style = MaterialTheme.typography.titleMedium` | Prefer theme typography |
| No contentDescription required | `contentDescription` required for images | Accessibility best practice |

## 6. Code Practice Setup

- **File:** Replace entire `MainActivity.kt`.
- **Package:** `com.example.rncomposeworkbook`.
- **Extra dependency:** Add Coil for network images in `build.gradle.kts` (app module):

```kotlin
implementation("io.coil-kt:coil-compose:2.6.0")
```

Sync Gradle, then paste Section 7 code and click **Run**.

## 7. Copy-Paste Working Code

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import android.widget.Toast
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.material3.Button
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import coil.compose.AsyncImage
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    TextButtonImageDemo(
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@Composable
fun ProfileCard(
    name: String,
    imageUrl: String,
    isFollowing: Boolean,
    onFollowClick: () -> Unit
) {
    Column(
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.spacedBy(12.dp),
        modifier = Modifier.padding(16.dp)
    ) {
        AsyncImage(
            model = imageUrl,
            contentDescription = "Profile photo of $name",
            modifier = Modifier
                .size(80.dp)
                .clip(CircleShape)
        )
        Text(text = name, style = MaterialTheme.typography.titleLarge)
        Button(onClick = onFollowClick) {
            Text(if (isFollowing) "Following" else "Follow")
        }
    }
}

@Composable
fun TextButtonImageDemo(modifier: Modifier = Modifier) {
    val context = LocalContext.current
    var isFollowing by remember { mutableStateOf(false) }

    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.spacedBy(16.dp, Alignment.CenterVertically)
    ) {
        Text(
            text = "Text, Button, Image",
            style = MaterialTheme.typography.headlineSmall
        )
        Text(
            text = "RN: Text + Pressable + Image → Compose: Text + Button + AsyncImage",
            style = MaterialTheme.typography.bodyMedium
        )
        ProfileCard(
            name = "Jane Doe",
            imageUrl = "https://picsum.photos/seed/jane/200",
            isFollowing = isFollowing,
            onFollowClick = {
                isFollowing = !isFollowing
                Toast.makeText(
                    context,
                    if (isFollowing) "Followed Jane!" else "Unfollowed Jane",
                    Toast.LENGTH_SHORT
                ).show()
            }
        )
    }
}

@Preview(showBackground = true)
@Composable
private fun TextButtonImageDemoPreview() {
    RNComposeWorkbookTheme {
        TextButtonImageDemo()
    }
}
```

## 8. How to Run

1. Add the Coil dependency and sync Gradle.
2. Ensure `INTERNET` permission is in `AndroidManifest.xml` (usually present by default).
3. Replace `MainActivity.kt`, fix package/theme, and run.

## 9. Expected Output

A centered profile card with a circular network image, the name "Jane Doe", and a **Follow** button. Tapping toggles the label to **Following** and shows a Toast message.

## 10. Practice Task

Add a second profile card below the first with a different name and image URL. Give each card its own independent follow state.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified code here.
```

### What I Changed

- 

## 12. Screenshot Proof

Screenshot showing the profile card with the image loaded and button in either Follow or Following state.

Suggested filename: `03-03-text-button-image.png`

## 13. Common Mistakes

- **Missing Coil dependency:** `AsyncImage` requires Coil; plain `Image` only works with local resources or painters.
- **Forgetting `contentDescription`:** Required for TalkBack accessibility.
- **Using `onPress` instead of `onClick`:** Compose buttons use `onClick`.
- **No internet permission:** Network images fail silently or show placeholders without `INTERNET` permission.

## 14. Summary

Compose's `Text`, `Button`, and `AsyncImage` map directly to React Native's core display and touch components. The main differences are Material 3 styling via theme typography, `onClick` instead of `onPress`, and Coil for loading remote images.
