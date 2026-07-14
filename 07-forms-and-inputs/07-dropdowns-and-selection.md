# Dropdowns and Selection

## 1. Goal

Build dropdown / picker selection with Material 3 `ExposedDropdownMenuBox`—mapping React Native `Picker` or custom select modals to Compose.

## 2. Why This Matters for React Native Developers

Forms often need single-select from a fixed list—country, category, role. RN uses `@react-native-picker/picker` or a modal list; Compose Material provides `ExposedDropdownMenuBox` for the standard anchored dropdown pattern.

## 3. React Native Mental Model

```tsx
<Picker
  selectedValue={country}
  onValueChange={setCountry}
>
  <Picker.Item label="USA" value="us" />
  <Picker.Item label="Canada" value="ca" />
</Picker>
```

Or a `Modal` with `FlatList` for custom pickers.

## 4. Jetpack Compose Mental Model

```kotlin
ExposedDropdownMenuBox(expanded = expanded, onExpandedChange = { expanded = it }) {
    OutlinedTextField(readOnly = true, value = selectedLabel, trailingIcon = { ExposedDropdownMenuDefaults.TrailingIcon(expanded) }, modifier = Modifier.menuAnchor())
    ExposedDropdownMenu(expanded = expanded, onDismissRequest = { expanded = false }) {
        options.forEach { option ->
            DropdownMenuItem(text = { Text(option) }, onClick = { ... })
        }
    }
}
```

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Native picker | `Picker` | `ExposedDropdownMenuBox` |
| Read-only display | Picker shows selected | `readOnly` TextField |
| Expand/collapse | Platform spinner | `expanded` boolean state |
| Option list | `Picker.Item` children | `DropdownMenuItem` in menu |
| Custom modal picker | Modal + FlatList | `ModalBottomSheet` + LazyColumn |
| Multi-select | Checklist in modal | `FilterChip` group or custom |
| Disabled state | `enabled={false}` | `enabled = false` on box |

## 6. Code Practice Setup

- **File:** Replace `MainActivity.kt` in your local Compose project.
- **Package:** `com.example.rncomposeworkbook`.
- **Dependencies:** Material 3 Compose template.
- **Action:** Paste Section 7 code, fix package/theme, then **Run**.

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
import androidx.compose.material3.DropdownMenuItem
import androidx.compose.material3.ExperimentalMaterial3Api
import androidx.compose.material3.ExposedDropdownMenuBox
import androidx.compose.material3.ExposedDropdownMenuDefaults
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme

data class Country(val code: String, val name: String)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    DropdownDemo(modifier = Modifier.padding(innerPadding))
                }
            }
        }
    }
}

private val countries = listOf(
    Country("us", "United States"),
    Country("ca", "Canada"),
    Country("uk", "United Kingdom"),
    Country("in", "India"),
    Country("au", "Australia")
)

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun DropdownDemo(modifier: Modifier = Modifier) {
    var expanded by remember { mutableStateOf(false) }
    var selected by remember { mutableStateOf(countries.first()) }

    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp)
    ) {
        Text("Dropdowns and Selection", style = MaterialTheme.typography.headlineSmall)
        Text(
            "ExposedDropdownMenuBox ≈ Picker / select modal",
            style = MaterialTheme.typography.bodyMedium
        )

        ExposedDropdownMenuBox(
            expanded = expanded,
            onExpandedChange = { expanded = it },
            modifier = Modifier.fillMaxWidth()
        ) {
            OutlinedTextField(
                value = selected.name,
                onValueChange = {},
                readOnly = true,
                label = { Text("Country") },
                trailingIcon = { ExposedDropdownMenuDefaults.TrailingIcon(expanded = expanded) },
                colors = ExposedDropdownMenuDefaults.outlinedTextFieldColors(),
                modifier = Modifier
                    .menuAnchor()
                    .fillMaxWidth()
            )
            ExposedDropdownMenu(
                expanded = expanded,
                onDismissRequest = { expanded = false }
            ) {
                countries.forEach { country ->
                    DropdownMenuItem(
                        text = { Text(country.name) },
                        onClick = {
                            selected = country
                            expanded = false
                        }
                    )
                }
            }
        }

        Text("Selected code: ${selected.code}", style = MaterialTheme.typography.titleMedium)
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Preview(showBackground = true)
@Composable
private fun DropdownDemoPreview() {
    RNComposeWorkbookTheme {
        DropdownDemo()
    }
}
```

## 8. How to Run

1. Paste into `MainActivity.kt`, fix package/theme.
2. Run, tap the Country field to expand menu.
3. Select a different country.

## 9. Expected Output

Read-only outlined field showing selected country. Tapping opens dropdown menu with five countries; selection updates label and code text below.

## 10. Practice Task

Add a second dropdown for "Role" (Developer, Designer, PM). Disable dropdown when loading flag is true. Replace with `ModalBottomSheet` + `LazyColumn` for 20+ options pattern (sketch in comments).

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Capture dropdown expanded with menu items visible.

Suggested filename: `07-07-dropdowns-and-selection.png`

## 13. Common Mistakes

- **Forgetting `readOnly = true` on TextField:** Keyboard opens instead of menu.
- **Missing `menuAnchor()` modifier:** Menu misaligns or fails to anchor (M3 API).
- **Not closing menu on select:** Set `expanded = false` in onClick.
- **Using editable TextField for free text + dropdown:** Split into separate fields.

## 14. Summary

Material 3's `ExposedDropdownMenuBox` covers standard single-select dropdowns—Compose's counterpart to RN `Picker`. Track `expanded` state, show selected label in a read-only field, and list options as `DropdownMenuItem`s. For long lists, prefer bottom sheet pickers.
