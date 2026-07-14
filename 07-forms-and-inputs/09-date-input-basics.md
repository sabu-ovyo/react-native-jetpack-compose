# Date Input Basics

## 1. Goal

Collect dates using Material 3 `DatePicker` in a dialog—the Compose approach to RN date pickers (`@react-native-community/datetimepicker`).

## 2. Why This Matters for React Native Developers

Birthdays, booking dates, and deadlines need platform-appropriate pickers—not free-text typing. RN opens a native modal picker; Compose Material 3 provides `DatePickerDialog` with `DatePickerState` for the same UX.

## 3. React Native Mental Model

```tsx
const [date, setDate] = useState(new Date());
const [show, setShow] = useState(false);

<Button title="Pick date" onPress={() => setShow(true)} />
{show && (
  <DateTimePicker
    value={date}
    mode="date"
    onChange={(e, selected) => {
      setShow(false);
      if (selected) setDate(selected);
    }}
  />
)}
```

## 4. Jetpack Compose Mental Model

```kotlin
val datePickerState = rememberDatePickerState()
var showDialog by remember { mutableStateOf(false) }

if (showDialog) {
    DatePickerDialog(
        onDismissRequest = { showDialog = false },
        confirmButton = { ... }
    ) { DatePicker(state = datePickerState) }
}
```

Display selected millis converted to local date string in a read-only field.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Jetpack Compose |
|---|---|---|
| Date picker UI | `@react-native-community/datetimepicker` | `DatePicker` in `DatePickerDialog` |
| Show/hide | Boolean + conditional render | `if (showDialog)` composable |
| Selected value | `Date` object | Epoch millis in `DatePickerState` |
| Display format | `date-fns` / `Intl` | `java.time` / `SimpleDateFormat` |
| Min/max date | `minimumDate` / `maximumDate` | `SelectableDates` on state |
| Time picking | `mode="time"` | `TimePicker` (separate component) |
| Input field trigger | Button opens picker | Read-only TextField + icon |

## 6. Code Practice Setup

- **File:** Replace `MainActivity.kt` in your local Compose project.
- **Package:** `com.example.rncomposeworkbook`.
- **Dependencies:** Material 3 Compose template (DatePicker included in Material3).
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
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.DateRange
import androidx.compose.material3.Button
import androidx.compose.material3.DatePicker
import androidx.compose.material3.DatePickerDialog
import androidx.compose.material3.ExperimentalMaterial3Api
import androidx.compose.material3.Icon
import androidx.compose.material3.IconButton
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.material3.TextButton
import androidx.compose.material3.rememberDatePickerState
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme
import java.text.SimpleDateFormat
import java.util.Date
import java.util.Locale

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    DateInputDemo(modifier = Modifier.padding(innerPadding))
                }
            }
        }
    }
}

private fun formatDate(millis: Long?): String {
    if (millis == null) return ""
    val formatter = SimpleDateFormat("MMM d, yyyy", Locale.getDefault())
    return formatter.format(Date(millis))
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun DateInputDemo(modifier: Modifier = Modifier) {
    val datePickerState = rememberDatePickerState()
    var showDialog by remember { mutableStateOf(false) }
    var selectedMillis by remember { mutableStateOf<Long?>(null) }

    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp)
    ) {
        Text("Date Input Basics", style = MaterialTheme.typography.headlineSmall)
        Text(
            "Tap field or button to open Material DatePicker dialog.",
            style = MaterialTheme.typography.bodyMedium
        )

        OutlinedTextField(
            value = formatDate(selectedMillis),
            onValueChange = {},
            readOnly = true,
            label = { Text("Birthday") },
            placeholder = { Text("Select a date") },
            modifier = Modifier.fillMaxWidth(),
            trailingIcon = {
                IconButton(onClick = { showDialog = true }) {
                    Icon(Icons.Default.DateRange, contentDescription = "Open date picker")
                }
            }
        )

        Button(onClick = { showDialog = true }) {
            Text("Pick date")
        }

        if (selectedMillis != null) {
            Text("Stored millis: $selectedMillis", style = MaterialTheme.typography.bodySmall)
        }
    }

    if (showDialog) {
        DatePickerDialog(
            onDismissRequest = { showDialog = false },
            confirmButton = {
                TextButton(onClick = {
                    selectedMillis = datePickerState.selectedDateMillis
                    showDialog = false
                }) {
                    Text("OK")
                }
            },
            dismissButton = {
                TextButton(onClick = { showDialog = false }) {
                    Text("Cancel")
                }
            }
        ) {
            DatePicker(state = datePickerState)
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Preview(showBackground = true)
@Composable
private fun DateInputDemoPreview() {
    RNComposeWorkbookTheme {
        DateInputDemo()
    }
}
```

## 8. How to Run

1. Paste into `MainActivity.kt`, fix package/theme.
2. Run, tap **Pick date** or calendar icon.
3. Select a date, confirm with **OK**.

## 9. Expected Output

Read-only birthday field opens Material date picker dialog. After confirmation, field shows formatted date like "Jul 14, 2026".

## 10. Practice Task

Add min date (today) and max date (+1 year) using `SelectableDates`. Clear date button. Explore `TimePicker` for appointment time in a second dialog.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Capture the DatePicker dialog open on screen.

Suggested filename: `07-09-date-input-basics.png`

## 13. Common Mistakes

- **Typing dates manually in TextField:** Use read-only + picker for fewer validation bugs.
- **Forgetting timezone when converting millis:** Use `java.time` with system zone for display.
- **Not handling dismiss:** Always set `showDialog = false` on cancel and confirm.
- **Missing `@OptIn(ExperimentalMaterial3Api::class)`:** DatePicker APIs may require opt-in on some versions.

## 14. Summary

Compose date input combines a read-only field with `DatePickerDialog`—parallel to RN's DateTimePicker modal. Store epoch millis, format for display, and validate range with `SelectableDates` when needed.
