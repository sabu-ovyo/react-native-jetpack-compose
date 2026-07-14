# State Hoisting vs Lifting State Up

## 1. Goal

Learn to hoist state to the nearest common ancestor composable—identical to React's "lifting state up" pattern—so child composables remain stateless and reusable.

## 2. Why This Matters for React Native Developers

You already lift state when a sibling needs the same data or when a parent orchestrates children. Compose follows the exact same principle: stateful composables are harder to test, preview, and reuse. Hoist state, pass values and callbacks down.

## 3. React Native Mental Model

```tsx
function TemperatureConverter() {
  const [celsius, setCelsius] = useState(0);
  const fahrenheit = (celsius * 9) / 5 + 32;

  return (
    <View>
      <CelsiusInput value={celsius} onChange={setCelsius} />
      <Text>{fahrenheit.toFixed(1)} °F</Text>
    </View>
  );
}

function CelsiusInput({ value, onChange }: { value: number; onChange: (v: number) => void }) {
  return (
    <TextInput
      value={String(value)}
      onChangeText={(t) => onChange(Number(t) || 0)}
    />
  );
}
```

State lives in the parent. Child receives `value` + `onChange`—a controlled component.

## 4. Jetpack Compose Mental Model

```kotlin
@Composable
fun TemperatureConverter() {
    var celsius by remember { mutableIntStateOf(0) }
    val fahrenheit = (celsius * 9f) / 5f + 32f

    Column {
        CelsiusSlider(value = celsius, onValueChange = { celsius = it })
        Text("${fahrenheit.toFixed(1)} °F")
    }
}

@Composable
fun CelsiusSlider(value: Int, onValueChange: (Int) -> Unit) {
    Slider(
        value = value.toFloat(),
        onValueChange = { onValueChange(it.toInt()) },
        valueRange = 0f..100f
    )
}
```

State in parent, stateless child receives value and callback. This is **state hoisting**.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Pattern name | Lifting state up | State hoisting |
| Stateful component | Has `useState` | Has `remember { mutableStateOf }` |
| Stateless component | Receives props only | Receives parameters + callbacks |
| Controlled input | `value` + `onChangeText` | `value` + `onValueChange` |
| Event callback naming | `onChange`, `onPress` | `onValueChange`, `onClick` |
| Where state lives | Lowest common ancestor | Lowest common ancestor |
| Benefits | Reusable, testable, previewable | Same |

## 6. Code Practice Setup

- **File:** Replace entire `MainActivity.kt`.
- **Package:** `com.example.rncomposeworkbook`.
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
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Slider
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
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
                    StateHoistingDemo(
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@Composable
fun CelsiusSlider(
    value: Int,
    onValueChange: (Int) -> Unit,
    modifier: Modifier = Modifier
) {
    Column(modifier = modifier) {
        Text("Celsius: $value°", style = MaterialTheme.typography.titleMedium)
        Slider(
            value = value.toFloat(),
            onValueChange = { onValueChange(it.toInt()) },
            valueRange = 0f..100f,
            modifier = Modifier.fillMaxWidth()
        )
    }
}

@Composable
fun TemperatureDisplay(celsius: Int, modifier: Modifier = Modifier) {
    val fahrenheit = (celsius * 9f) / 5f + 32f
    Column(
        modifier = modifier,
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.spacedBy(4.dp)
    ) {
        Text(
            text = "${fahrenheit.toInt()}°F",
            style = MaterialTheme.typography.displayMedium
        )
        Text(
            text = when {
                celsius < 15 -> "Cold ❄️"
                celsius < 30 -> "Mild 🌤️"
                else -> "Hot ☀️"
            },
            style = MaterialTheme.typography.titleLarge
        )
    }
}

@Composable
fun StateHoistingDemo(modifier: Modifier = Modifier) {
    // State hoisted here — children are stateless
    var celsius by remember { mutableIntStateOf(20) }

    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(24.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(
            text = "State Hoisting",
            style = MaterialTheme.typography.headlineSmall
        )
        Text(
            text = "State lives in the parent. Children receive value + callback.",
            style = MaterialTheme.typography.bodyMedium
        )
        CelsiusSlider(
            value = celsius,
            onValueChange = { celsius = it }
        )
        TemperatureDisplay(celsius = celsius)
    }
}

@Preview(showBackground = true)
@Composable
private fun StateHoistingDemoPreview() {
    RNComposeWorkbookTheme {
        StateHoistingDemo()
    }
}
```

## 8. How to Run

1. Replace `MainActivity.kt` with the code above.
2. Fix package and theme import.
3. Run on emulator or device.

## 9. Expected Output

A temperature converter with a slider (0–100°C) and a large Fahrenheit display with a weather emoji label. Moving the slider updates both the Celsius label and Fahrenheit conversion in real time.

## 10. Practice Task

Hoist a second piece of state: a `unit: String` toggling between `"C"` and `"F"`. Add a button that flips the unit and shows the temperature in the selected scale. Keep `CelsiusSlider` and `TemperatureDisplay` stateless.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified code here.
```

### What I Changed

- 

## 12. Screenshot Proof

Screenshot showing the slider at a non-default value with the converted temperature displayed.

Suggested filename: `04-04-state-hoisting.png`

## 13. Common Mistakes

- **State in leaf composables:** Makes preview and reuse harder.
- **Not passing callbacks:** Child can't report changes upward.
- **Hoisting too high:** State in the root composable causes unnecessary recompositions—hoist to the lowest sufficient ancestor.
- **Mutating state inside stateless composables:** Stateless means no `remember { mutableStateOf }` inside.

## 14. Summary

State hoisting in Compose is identical to lifting state up in React. Move state to the parent, pass `value` and `onValueChange` to children, and keep leaf composables stateless. This pattern is the foundation of well-structured Compose UI.
