# Theme: Colors, Typography, Shapes

## 1. Goal

Learn how Material 3 theming in Compose centralizes colors, typography, and shapes—similar to a React Native theme provider—and how to use theme tokens instead of hardcoded values.

## 2. Why This Matters for React Native Developers

In React Native you might use a theme context or styled-components for consistent colors and fonts. Compose projects generate a theme file (`Theme.kt`, `Color.kt`, `Type.kt`) that wraps your app in `MaterialTheme`, giving every composable access to design tokens.

## 3. React Native Mental Model

```tsx
const theme = {
  colors: { primary: "#6200EE", background: "#FFFFFF", text: "#1A1A1A" },
  fonts: { heading: 24, body: 16, caption: 12 },
};

const ThemeContext = createContext(theme);

function ThemedButton({ label }: { label: string }) {
  const { colors, fonts } = useContext(ThemeContext);
  return (
    <Pressable style={{ backgroundColor: colors.primary, padding: 12, borderRadius: 8 }}>
      <Text style={{ color: "#FFF", fontSize: fonts.body }}>{label}</Text>
    </Pressable>
  );
}
```

Theme is a JS object consumed via context. Dark mode requires a separate theme object or conditional logic.

## 4. Jetpack Compose Mental Model

```kotlin
// Generated in ui/theme/ — you customize these files
private val LightColorScheme = lightColorScheme(primary = Color(0xFF6200EE), ...)
private val AppTypography = Typography(titleLarge = TextStyle(fontSize = 24.sp), ...)

@Composable
fun AppTheme(content: @Composable () -> Unit) {
    MaterialTheme(colorScheme = LightColorScheme, typography = AppTypography) {
        content()
    }
}

@Composable
fun ThemedButton(label: String) {
    Button(onClick = {}) {
        Text(label, style = MaterialTheme.typography.bodyLarge)
    }
}
```

Access tokens via `MaterialTheme.colorScheme.*`, `MaterialTheme.typography.*`, and `MaterialTheme.shapes.*`. Dark mode is handled by passing a dark color scheme.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Theme definition | JS object / context | `Color.kt`, `Type.kt`, `Theme.kt` |
| Access colors | `theme.colors.primary` | `MaterialTheme.colorScheme.primary` |
| Access fonts | `theme.fonts.body` | `MaterialTheme.typography.bodyLarge` |
| Shapes / radius | Inline styles | `MaterialTheme.shapes.medium` |
| Provider | `<ThemeContext.Provider>` | `MaterialTheme { }` in `setContent` |
| Dark mode | Manual toggle / Appearance API | `darkColorScheme()` / system setting |
| Custom tokens | Extend theme object | Extend `ColorScheme` or use composition locals |

## 6. Code Practice Setup

- **File:** Replace entire `MainActivity.kt`.
- **Package:** `com.example.rncomposeworkbook`.
- **Note:** This demo uses the generated `RNComposeWorkbookTheme`. To customize colors, edit `ui/theme/Color.kt` in your project.
- **Action:** Paste Section 7, fix package/theme, click **Run**.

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
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.Button
import androidx.compose.material3.ButtonDefaults
import androidx.compose.material3.Card
import androidx.compose.material3.CardDefaults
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
                ThemeDemoScreen()
            }
        }
    }
}

@Composable
fun ThemeTokenSwatch(label: String, colorLabel: String) {
    Column(verticalArrangement = Arrangement.spacedBy(4.dp)) {
        Text(label, style = MaterialTheme.typography.labelMedium)
        Surface(
            modifier = Modifier.fillMaxWidth(),
            color = MaterialTheme.colorScheme.primaryContainer,
            shape = RoundedCornerShape(MaterialTheme.shapes.medium.topStart)
        ) {
            Text(
                text = colorLabel,
                modifier = Modifier.padding(12.dp),
                style = MaterialTheme.typography.bodyMedium,
                color = MaterialTheme.colorScheme.onPrimaryContainer
            )
        }
    }
}

@Composable
fun ThemeDemoScreen() {
    Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(innerPadding)
                .padding(24.dp),
            verticalArrangement = Arrangement.spacedBy(16.dp)
        ) {
            Text(
                text = "Theme: Colors, Typography, Shapes",
                style = MaterialTheme.typography.headlineSmall
            )
            Text(
                text = "All styling below comes from MaterialTheme tokens — not hardcoded values.",
                style = MaterialTheme.typography.bodyMedium,
                color = MaterialTheme.colorScheme.onSurfaceVariant
            )

            Text("Typography Scale", style = MaterialTheme.typography.titleMedium)
            Text("headlineSmall", style = MaterialTheme.typography.headlineSmall)
            Text("titleMedium", style = MaterialTheme.typography.titleMedium)
            Text("bodyLarge", style = MaterialTheme.typography.bodyLarge)
            Text("labelSmall", style = MaterialTheme.typography.labelSmall)

            Text("Color Roles", style = MaterialTheme.typography.titleMedium)
            ThemeTokenSwatch("Primary Container", "MaterialTheme.colorScheme.primaryContainer")
            ThemeTokenSwatch("Secondary Container", "MaterialTheme.colorScheme.secondaryContainer")

            Card(
                modifier = Modifier.fillMaxWidth(),
                shape = MaterialTheme.shapes.large,
                colors = CardDefaults.cardColors(
                    containerColor = MaterialTheme.colorScheme.surfaceVariant
                )
            ) {
                Column(
                    modifier = Modifier.padding(16.dp),
                    verticalArrangement = Arrangement.spacedBy(8.dp)
                ) {
                    Text("Shaped Card", style = MaterialTheme.typography.titleLarge)
                    Text(
                        "Corner radius from MaterialTheme.shapes.large",
                        style = MaterialTheme.typography.bodySmall
                    )
                    Button(
                        onClick = {},
                        colors = ButtonDefaults.buttonColors(
                            containerColor = MaterialTheme.colorScheme.primary
                        )
                    ) {
                        Text("Themed Button")
                    }
                }
            }
        }
    }
}

@Preview(showBackground = true)
@Composable
private fun ThemeDemoScreenPreview() {
    RNComposeWorkbookTheme {
        ThemeDemoScreen()
    }
}
```

## 8. How to Run

1. Replace `MainActivity.kt` with the code above.
2. Fix package and theme import.
3. Run on emulator or device.
4. Optional: Toggle dark mode on the device to see theme tokens adapt automatically.

## 9. Expected Output

A screen displaying typography samples at different scale levels, color role swatches using theme containers, and a shaped card with a themed button—all styled exclusively through `MaterialTheme` tokens.

## 10. Practice Task

Open `ui/theme/Color.kt` in your project and change the primary color. Rebuild and confirm the button and swatches update. Add a `@Preview` with `uiMode = UI_MODE_NIGHT_YES` to compare light and dark color schemes.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified code here.
```

### What I Changed

- 

## 12. Screenshot Proof

Screenshot showing typography scale, color swatches, and the shaped card.

Suggested filename: `03-10-theme-colors-typography-shapes.png`

## 13. Common Mistakes

- **Hardcoding colors:** `Color(0xFF6200EE)` bypasses theming—use `MaterialTheme.colorScheme.primary`.
- **Hardcoding font sizes:** Use `MaterialTheme.typography.*` for consistent scale.
- **Editing Theme.kt without updating Color.kt:** Colors are defined separately; change the source files.
- **Not testing dark mode:** Theme tokens should work in both light and dark—always verify both.

## 14. Summary

Compose theming centralizes design tokens in generated `Color.kt`, `Type.kt`, and `Theme.kt` files. Access them via `MaterialTheme.colorScheme`, `MaterialTheme.typography`, and `MaterialTheme.shapes`—the Compose equivalent of a React Native theme context. Always prefer theme tokens over hardcoded values for consistency and automatic dark mode support.
