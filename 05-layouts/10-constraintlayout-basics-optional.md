# ConstraintLayout Basics (Optional)

## 1. Goal

Get introduced to Compose `ConstraintLayout` for complex layouts with positional relationships—similar to CSS absolute/flex hybrid layouts or react-native-constraint-layout—when Column/Row/Box aren't enough.

## 2. Why This Matters for React Native Developers

Most RN layouts use Flexbox. Occasionally you need precise positioning—overlapping elements, percentage-based anchors, or chains. ConstraintLayout handles these cases without deep nesting, similar to Android XML ConstraintLayout or CSS constraint-based layouts.

## 3. React Native Mental Model

```tsx
// Complex overlapping layout — often requires absolute positioning
<View style={{ width: 300, height: 200 }}>
  <Image style={{ width: "100%", height: "100%" }} source={bg} />
  <Text style={{ position: "absolute", bottom: 16, left: 16, color: "white" }}>
    Overlay Title
  </Text>
  <View style={{ position: "absolute", top: 8, right: 8 }}>
    <Badge />
  </View>
</View>
```

Multiple absolute-positioned children inside a relative container.

## 4. Jetpack Compose Mental Model

```kotlin
ConstraintLayout(modifier = Modifier.fillMaxSize()) {
    val (image, title, badge) = createRefs()

    Image(
        modifier = Modifier.constrainAs(image) {
            top.linkTo(parent.top)
            start.linkTo(parent.start)
            end.linkTo(parent.end)
            width = Dimension.fillToConstraints
            height = Dimension.ratio("16:9")
        }
    )
    Text("Overlay Title", Modifier.constrainAs(title) {
        bottom.linkTo(image.bottom, margin = 16.dp)
        start.linkTo(image.start, margin = 16.dp)
    })
}
```

Elements are positioned relative to parent or other elements via constraints.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose ConstraintLayout |
|---|---|---|
| Default layout | Flexbox (View) | Column/Row/Box |
| Absolute positioning | `position: 'absolute'` | `constrainAs` with links |
| Anchor to parent | top/left/right/bottom: 0 | `linkTo(parent.top)` etc. |
| Anchor to sibling | Manual calculation | `linkTo(other.bottom)` |
| Aspect ratio | AspectRatio component | `Dimension.ratio("16:9")` |
| Percent width | Percentage width string | `Dimension.percent(0.5f)` |
| Dependency | None (built-in) | `constraintlayout-compose` library |
| When to use | Rarely needed | Complex/overlapping layouts |

## 6. Code Practice Setup

- **File:** Replace entire `MainActivity.kt`.
- **Package:** `com.example.rncomposeworkbook`.
- **Dependency required:** Add to `build.gradle.kts` (app module):

```kotlin
implementation("androidx.constraintlayout:constraintlayout-compose:1.1.0")
```

Sync Gradle, paste Section 7 code, fix package/theme, click **Run**.

## 7. Copy-Paste Working Code

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.background
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import androidx.constraintlayout.compose.ConstraintLayout
import androidx.constraintlayout.compose.Dimension
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    ConstraintLayoutDemo(
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@Composable
fun ConstraintLayoutDemo(modifier: Modifier = Modifier) {
    ConstraintLayout(
        modifier = modifier
            .fillMaxSize()
            .padding(16.dp)
    ) {
        val (header, heroImage, heroTitle, heroBadge, card1, card2, footer) = createRefs()

        Text(
            text = "ConstraintLayout Basics",
            style = MaterialTheme.typography.headlineSmall,
            modifier = Modifier.constrainAs(header) {
                top.linkTo(parent.top)
                start.linkTo(parent.start)
            }
        )

        // Hero image — 16:9 ratio, full width
        androidx.compose.foundation.layout.Box(
            modifier = Modifier
                .constrainAs(heroImage) {
                    top.linkTo(header.bottom, margin = 16.dp)
                    start.linkTo(parent.start)
                    end.linkTo(parent.end)
                    width = Dimension.fillToConstraints
                    height = Dimension.ratio("16:9")
                }
                .clip(RoundedCornerShape(12.dp))
                .background(MaterialTheme.colorScheme.primaryContainer)
        )

        // Badge — top-right of hero
        Text(
            text = "NEW",
            color = MaterialTheme.colorScheme.onPrimary,
            style = MaterialTheme.typography.labelLarge,
            modifier = Modifier
                .constrainAs(heroBadge) {
                    top.linkTo(heroImage.top, margin = 12.dp)
                    end.linkTo(heroImage.end, margin = 12.dp)
                }
                .background(
                    MaterialTheme.colorScheme.primary,
                    RoundedCornerShape(4.dp)
                )
                .padding(horizontal = 8.dp, vertical = 4.dp)
        )

        // Title — bottom-left of hero (overlay)
        Text(
            text = "Hero Overlay Title",
            color = MaterialTheme.colorScheme.onPrimaryContainer,
            fontWeight = FontWeight.Bold,
            style = MaterialTheme.typography.titleLarge,
            modifier = Modifier.constrainAs(heroTitle) {
                bottom.linkTo(heroImage.bottom, margin = 16.dp)
                start.linkTo(heroImage.start, margin = 16.dp)
            }
        )

        // Two cards side by side — each 50% width
        androidx.compose.foundation.layout.Box(
            modifier = Modifier
                .constrainAs(card1) {
                    top.linkTo(heroImage.bottom, margin = 16.dp)
                    start.linkTo(parent.start)
                    end.linkTo(card2.start, margin = 8.dp)
                    width = Dimension.percent(0.5f)
                    height = Dimension.value(80.dp)
                }
                .clip(RoundedCornerShape(8.dp))
                .background(MaterialTheme.colorScheme.secondaryContainer),
            contentAlignment = androidx.compose.ui.Alignment.Center
        ) {
            Text("Card 1", style = MaterialTheme.typography.titleMedium)
        }

        androidx.compose.foundation.layout.Box(
            modifier = Modifier
                .constrainAs(card2) {
                    top.linkTo(heroImage.bottom, margin = 16.dp)
                    start.linkTo(card1.end, margin = 8.dp)
                    end.linkTo(parent.end)
                    width = Dimension.percent(0.5f)
                    height = Dimension.value(80.dp)
                }
                .clip(RoundedCornerShape(8.dp))
                .background(MaterialTheme.colorScheme.tertiaryContainer),
            contentAlignment = androidx.compose.ui.Alignment.Center
        ) {
            Text("Card 2", style = MaterialTheme.typography.titleMedium)
        }

        Text(
            text = "Footer — pinned to bottom",
            style = MaterialTheme.typography.bodyMedium,
            color = MaterialTheme.colorScheme.onSurfaceVariant,
            modifier = Modifier
                .constrainAs(footer) {
                    bottom.linkTo(parent.bottom)
                    start.linkTo(parent.start)
                    end.linkTo(parent.end)
                    width = Dimension.fillToConstraints
                }
                .padding(8.dp)
        )
    }
}

@Preview(showBackground = true)
@Composable
private fun ConstraintLayoutDemoPreview() {
    RNComposeWorkbookTheme {
        ConstraintLayoutDemo()
    }
}
```

## 8. How to Run

1. Add the ConstraintLayout Compose dependency to `build.gradle.kts`.
2. Sync Gradle.
3. Replace `MainActivity.kt`, fix package/theme.
4. Run on emulator or device.

## 9. Expected Output

A complex layout with: a header title, a 16:9 hero box with "NEW" badge (top-right) and overlay title (bottom-left), two equal-width cards below the hero, and a footer pinned to the bottom of the screen.

## 10. Practice Task

Add a circular avatar `Box` constrained to overlap the bottom edge of the hero image (half inside, half outside)—centered horizontally. This mimics a common profile-header pattern.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified code here.
```

### What I Changed

- 

## 12. Screenshot Proof

Screenshot showing the hero overlay with badge and title, plus the two cards below.

Suggested filename: `05-10-constraintlayout-basics.png`

## 13. Common Mistakes

- **Missing dependency:** ConstraintLayout is not part of core Compose—add the library.
- **Forgetting `createRefs()`:** Each positioned element needs a ref from `createRefs()`.
- **Using ConstraintLayout for simple layouts:** Column/Row/Box are simpler for 90% of cases.
- **Circular constraints:** Element A links to B, B links to A—causes layout errors.

## 14. Summary

ConstraintLayout is an optional advanced tool for complex, overlapping layouts with positional relationships. It requires an extra dependency and `constrainAs` syntax. Prefer Column/Row/Box for most layouts—reach for ConstraintLayout when you need chains, ratios, or sibling-anchored positioning that would require deep nesting otherwise.
