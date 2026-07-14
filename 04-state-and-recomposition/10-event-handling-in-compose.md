# Event Handling in Compose

## 1. Goal

Master event handling in Compose—click, value change, and gesture callbacks—and understand how events flow upward through lambda parameters, matching React Native's callback prop pattern.

## 2. Why This Matters for React Native Developers

Event handling is identical in concept: child components report user actions to parents via callbacks. The API names differ (`onPress` → `onClick`, `onChangeText` → `onValueChange`) but the unidirectional data flow pattern is the same.

## 3. React Native Mental Model

```tsx
function Controls() {
  const [volume, setVolume] = useState(50);
  const [isMuted, setIsMuted] = useState(false);

  return (
    <View>
      <Button title="Mute" onPress={() => setIsMuted(!isMuted)} />
      <Slider
        value={volume}
        onValueChange={setVolume}
        disabled={isMuted}
      />
      <Pressable onPress={() => setVolume(100)}>
        <Text>Max Volume</Text>
      </Pressable>
    </View>
  );
}
```

Events are callbacks passed to components or inline lambdas.

## 4. Jetpack Compose Mental Model

```kotlin
@Composable
fun Controls() {
    var volume by remember { mutableFloatStateOf(50f) }
    var isMuted by remember { mutableStateOf(false) }

    Column {
        Button(onClick = { isMuted = !isMuted }) { Text("Mute") }
        Slider(
            value = volume,
            onValueChange = { volume = it },
            enabled = !isMuted
        )
        Text(
            "Max Volume",
            modifier = Modifier.clickable { volume = 100f }
        )
    }
}
```

Same pattern: callbacks as parameters or modifier-based click handlers.

## 5. React Native vs Jetpack Compose Comparison

| Event | React Native | Jetpack Compose |
|---|---|---|
| Button tap | `onPress` | `onClick` |
| Text input change | `onChangeText` | `onValueChange` |
| Switch toggle | `onValueChange` | `onCheckedChange` |
| Slider drag | `onValueChange` | `onValueChange` |
| Generic tap | `Pressable onPress` | `Modifier.clickable { }` |
| Long press | `onLongPress` | `Modifier.combinedClickable(onLongClick = {})` |
| Event payload | Callback arguments | Lambda parameters |
| Disabled state | `disabled` prop | `enabled = false` parameter |

## 6. Code Practice Setup

- **File:** Replace entire `MainActivity.kt`.
- **Package:** `com.example.rncomposeworkbook`.
- **Action:** Paste Section 7, fix package/theme, click **Run**.

## 7. Copy-Paste Working Code

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import android.widget.Toast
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
import androidx.compose.material3.Button
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.OutlinedButton
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Slider
import androidx.compose.material3.Switch
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableFloatStateOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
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
                    EventHandlingDemo(
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@Composable
fun EventHandlingDemo(modifier: Modifier = Modifier) {
    val context = LocalContext.current
    var volume by remember { mutableFloatStateOf(50f) }
    var isMuted by remember { mutableStateOf(false) }
    var lastEvent by remember { mutableStateOf("No events yet") }

    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(
            text = "Event Handling in Compose",
            style = MaterialTheme.typography.headlineSmall
        )

        Text(
            text = "Volume: ${volume.toInt()}${if (isMuted) " (muted)" else ""}",
            style = MaterialTheme.typography.displaySmall
        )

        // onValueChange event
        Slider(
            value = volume,
            onValueChange = {
                volume = it
                lastEvent = "Slider changed to ${it.toInt()}"
            },
            valueRange = 0f..100f,
            enabled = !isMuted,
            modifier = Modifier.fillMaxWidth()
        )

        // onCheckedChange event
        Row(
            verticalAlignment = Alignment.CenterVertically,
            horizontalArrangement = Arrangement.spacedBy(8.dp)
        ) {
            Text("Mute")
            Switch(
                checked = isMuted,
                onCheckedChange = {
                    isMuted = it
                    lastEvent = if (it) "Muted" else "Unmuted"
                }
            )
        }

        // onClick events
        Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
            Button(onClick = {
                volume = 100f
                lastEvent = "Max volume (Button onClick)"
                Toast.makeText(context, "Max volume!", Toast.LENGTH_SHORT).show()
            }) {
                Text("Max")
            }
            OutlinedButton(onClick = {
                volume = 0f
                lastEvent = "Min volume (OutlinedButton onClick)"
            }) {
                Text("Min")
            }
        }

        // Modifier.clickable event
        Text(
            text = "Double-tap area: set volume to 75",
            modifier = Modifier
                .clickable {
                    volume = 75f
                    lastEvent = "Clickable text tapped"
                }
                .padding(12.dp),
            style = MaterialTheme.typography.bodyMedium,
            color = MaterialTheme.colorScheme.primary
        )

        Text(
            text = "Last event: $lastEvent",
            style = MaterialTheme.typography.bodySmall,
            color = MaterialTheme.colorScheme.onSurfaceVariant
        )
    }
}

@Preview(showBackground = true)
@Composable
private fun EventHandlingDemoPreview() {
    RNComposeWorkbookTheme {
        EventHandlingDemo()
    }
}
```

## 8. How to Run

1. Replace `MainActivity.kt` with the code above.
2. Fix package and theme import.
3. Run on emulator or device.

## 9. Expected Output

A volume control screen with slider, mute switch, Max/Min buttons, and a clickable text area. Every interaction updates the "Last event" label at the bottom. Max button also shows a Toast.

## 10. Practice Task

Add a `Modifier.combinedClickable` on the volume display text: single tap resets to 50, long press shows a Toast with "Long pressed!" Track both in `lastEvent`.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified code here.
```

### What I Changed

- 

## 12. Screenshot Proof

Screenshot showing the volume control with a non-default volume and a logged event message.

Suggested filename: `04-10-event-handling-in-compose.png`

## 13. Common Mistakes

- **Using LaunchedEffect for clicks:** Events belong in `onClick`/`onValueChange`, not effects.
- **Creating new lambdas that capture unstable refs:** Usually fine, but can cause recomposition in performance-sensitive lists.
- **Forgetting `enabled = false`:** Disabled components won't fire events—same as RN.
- **Using `onPress` naming:** Compose uses `onClick`—a common RN habit to unlearn.

## 14. Summary

Event handling in Compose mirrors React Native: callbacks flow upward through lambda parameters. Use `onClick` for buttons, `onValueChange` for inputs, and `Modifier.clickable` for generic tap targets. The unidirectional event flow pattern you know from RN applies directly.
