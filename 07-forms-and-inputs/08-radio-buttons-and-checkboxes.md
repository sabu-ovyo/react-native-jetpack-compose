# Radio Buttons and Checkboxes

## 1. Goal

Build single-select (radio) and multi-select (checkbox) form controls—mapping RN touchable options to Compose `RadioButton` and `Checkbox`.

## 2. Why This Matters for React Native Developers

Settings screens, surveys, and consent forms use radios for exclusive choice and checkboxes for toggles. RN often uses custom `Pressable` rows; Compose has Material components with proper semantics built in.

## 3. React Native Mental Model

```tsx
// Radio — one selected plan
{plans.map((plan) => (
  <Pressable key={plan} onPress={() => setSelected(plan)}>
    <View style={{ flexDirection: "row" }}>
      <Radio value={selected === plan} />
      <Text>{plan}</Text>
    </View>
  </Pressable>
))}

// Checkbox — multiple interests
<Checkbox value={agreed} onValueChange={setAgreed} />
```

## 4. Jetpack Compose Mental Model

```kotlin
plans.forEach { plan ->
    Row(Modifier.clickable { selectedPlan = plan }) {
        RadioButton(selected = selectedPlan == plan, onClick = { selectedPlan = plan })
        Text(plan)
    }
}

Checkbox(checked = agreed, onCheckedChange = { agreed = it })
```

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Single select list | Radio / custom | `RadioButton` + group state |
| Multi select / toggle | `Checkbox` / Switch | `Checkbox` / `Switch` |
| Row tap target | Wrap in Pressable | `Modifier.clickable` on Row |
| Disabled | `disabled` prop | `enabled = false` |
| Tri-state checkbox | Partial support | `TriStateCheckbox` |
| Switch for boolean | `Switch` | `Switch` (prefer over checkbox for on/off) |
| Accessibility | `accessibilityRole` | Built into Material components |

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
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Checkbox
import androidx.compose.material3.HorizontalDivider
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.RadioButton
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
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
                    RadioCheckboxDemo(modifier = Modifier.padding(innerPadding))
                }
            }
        }
    }
}

private val plans = listOf("Free", "Pro", "Team")
private val interests = listOf("Kotlin", "Compose", "Android", "Design")

@Composable
fun RadioCheckboxDemo(modifier: Modifier = Modifier) {
    var selectedPlan by remember { mutableStateOf(plans[1]) }
    var selectedInterests by remember { mutableStateOf(setOf("Compose")) }
    var termsAccepted by remember { mutableStateOf(false) }

    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        Text("Radio Buttons and Checkboxes", style = MaterialTheme.typography.headlineSmall)

        Text("Plan (radio — pick one)", style = MaterialTheme.typography.titleMedium)
        plans.forEach { plan ->
            Row(
                modifier = Modifier
                    .fillMaxWidth()
                    .clickable { selectedPlan = plan }
                    .padding(vertical = 4.dp),
                verticalAlignment = Alignment.CenterVertically
            ) {
                RadioButton(
                    selected = selectedPlan == plan,
                    onClick = { selectedPlan = plan }
                )
                Text(plan, modifier = Modifier.padding(start = 8.dp))
            }
        }

        HorizontalDivider(modifier = Modifier.padding(vertical = 8.dp))

        Text("Interests (checkboxes — pick many)", style = MaterialTheme.typography.titleMedium)
        interests.forEach { interest ->
            Row(
                modifier = Modifier
                    .fillMaxWidth()
                    .clickable {
                        selectedInterests = if (interest in selectedInterests) {
                            selectedInterests - interest
                        } else {
                            selectedInterests + interest
                        }
                    }
                    .padding(vertical = 4.dp),
                verticalAlignment = Alignment.CenterVertically
            ) {
                Checkbox(
                    checked = interest in selectedInterests,
                    onCheckedChange = { checked ->
                        selectedInterests = if (checked) selectedInterests + interest
                        else selectedInterests - interest
                    }
                )
                Text(interest, modifier = Modifier.padding(start = 8.dp))
            }
        }

        HorizontalDivider(modifier = Modifier.padding(vertical = 8.dp))

        Row(verticalAlignment = Alignment.CenterVertically) {
            Checkbox(checked = termsAccepted, onCheckedChange = { termsAccepted = it })
            Text("I accept the terms", modifier = Modifier.padding(start = 8.dp))
        }

        Text("Plan: $selectedPlan", style = MaterialTheme.typography.bodyMedium)
        Text("Interests: ${selectedInterests.joinToString()}", style = MaterialTheme.typography.bodyMedium)
        Text("Terms: $termsAccepted", style = MaterialTheme.typography.bodyMedium)
    }
}

@Preview(showBackground = true)
@Composable
private fun RadioCheckboxDemoPreview() {
    RNComposeWorkbookTheme {
        RadioCheckboxDemo()
    }
}
```

## 8. How to Run

1. Paste into `MainActivity.kt`, fix package/theme.
2. Run, select different plans and interests.
3. Toggle terms checkbox.

## 9. Expected Output

Three plan radios (Pro selected by default), four interest checkboxes (Compose checked), terms checkbox, and summary lines updating at bottom.

## 10. Practice Task

Disable **Team** plan radio with `enabled = false`. Replace terms checkbox with `Switch`. Require terms accepted before showing a Submit button.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Show form with one radio selected, multiple checkboxes checked, and summary text visible.

Suggested filename: `07-08-radio-buttons-and-checkboxes.png`

## 13. Common Mistakes

- **Multiple radios without shared state:** Each radio needs same `selected` comparison variable.
- **Checkbox only on box, not row:** Users expect whole row tappable—add Row `clickable`.
- **Using checkbox for two-option exclusive choice:** Use radio for mutually exclusive options.
- **Duplicate toggle logic:** Sync Row click and checkbox `onCheckedChange` carefully.

## 14. Summary

Radio buttons enforce single selection; checkboxes allow multiple or boolean toggles—same as RN patterns. Compose Material components handle semantics; wrap rows in `clickable` for larger tap targets and keep selection state in `remember`.
