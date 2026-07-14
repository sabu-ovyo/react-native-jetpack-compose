# AndroidManifest Explained

## 1. Goal

Read and lightly edit `AndroidManifest.xml`—app name, launcher activity, permissions, and package visibility—mapping it to `app.json`, `Info.plist`, and native config you touch in React Native.

## 2. Why This Matters for React Native Developers

RN hides manifest edits behind Expo config plugins or rare ejects. Compose developers open manifest for **permissions**, **deep links**, **exported activities**, and **application theme**. Wrong launcher intent = app not in drawer; missing permission = runtime crash on camera/location lessons later.

## 3. React Native Mental Model

```xml
<!-- android/app/src/main/AndroidManifest.xml (RN) -->
<application android:name=".MainApplication" ...>
  <activity android:name=".MainActivity" ...>
    <intent-filter>
      <action android:name="android.intent.action.MAIN" />
      <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
  </activity>
</application>
```

Expo maps config → manifest at prebuild. You think in JSON:

```json
{ "expo": { "name": "My App", "android": { "permissions": [] } } }
```

## 4. Jetpack Compose Mental Model

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/Theme.RnComposeWorkbook">
        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:theme="@style/Theme.RnComposeWorkbook">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

- **`android:label`** — launcher name (`@string/app_name`)
- **`MAIN` + `LAUNCHER`** — icon entry point
- **`android:exported="true"`** — required for launcher on modern SDK
- **Permissions** — declared at manifest top level

## 5. React Native vs Jetpack Compose Comparison

| Config | React Native / Expo | AndroidManifest |
|--------|---------------------|-----------------|
| App display name | `expo.name` / strings | `android:label` + `strings.xml` |
| Launcher entry | MainActivity intent | same pattern |
| Permissions | `app.json` permissions | `<uses-permission>` |
| Deep links | intent filters + config | `<intent-filter>` data tags |
| Icons | adaptive icon config | `@mipmap/ic_launcher` |
| Cleartext HTTP | network security config | manifest + network config |
| JS entry | not in manifest | N/A — Kotlin activity |

## 6. Code Practice Setup

1. Open `app/src/main/AndroidManifest.xml`.
2. Open `res/values/strings.xml` → find `app_name`.
3. Paste Section 7 `MainActivity` (shows label from manifest chain).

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
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RnComposeWorkbookTheme

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RnComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    ManifestExplainedScreen(Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
private fun ManifestExplainedScreen(modifier: Modifier = Modifier) {
    val context = LocalContext.current
    val appLabel = context.applicationInfo.loadLabel(context.packageManager).toString()
    val activityName = MainActivity::class.java.simpleName

    Column(
        modifier = modifier.padding(24.dp).fillMaxSize(),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        Text("AndroidManifest", style = MaterialTheme.typography.headlineMedium)
        Text("Launcher label: $appLabel")
        Text("from android:label → @string/app_name")
        Text("Launcher activity: $activityName")
        Text("MAIN + LAUNCHER intent in manifest")
    }
}
```

## 8. How to Run

Run ▶; compare launcher icon label under app with on-screen `Launcher label`.

## 9. Expected Output

On-screen label matches home screen app name; activity name `MainActivity`.

## 10. Practice Task

1. Change `app_name` in `strings.xml` to `Compose Workbook`; sync/run—see launcher label update.
2. In manifest, locate `android:exported` on `MainActivity`—note value in Section 11.
3. Add harmless comment in manifest XML above `<application>` documenting you read it.
4. Revert or keep new name—your choice; screenshot with new label.

## 11. Practice Area

### My Practiced Code

```kotlin


```

### What I Changed

- 
- 
- 

## 12. Screenshot Proof

**Filename:** `02-android-project-basics-05-androidmanifest-explained.png`

Include UI showing launcher label; optional second shot of manifest in editor.

## 13. Common Mistakes

- **Removing LAUNCHER intent** — app won't appear in app drawer.
- **Wrong activity class path** — must match Kotlin class relative to package.
- **Forgetting exported flag** — build warnings/failures on newer SDK targets.
- **Editing merged manifest without checking Merged Manifest view** — use Studio **Merged Manifest** tab.
- **Putting composables in manifest** — XML only; keep UI in Kotlin.

## 14. Summary

`AndroidManifest.xml` is the RN `app.json` + native activity registration in one file. Launcher label, `MainActivity` intent filter, and future permissions all start here—read it early, fear it less.
