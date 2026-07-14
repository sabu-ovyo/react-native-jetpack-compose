# Android Studio Setup

## 1. Goal

Install Android Studio, install required SDK components, and confirm you can open a project and launch an emulator—your Compose equivalent of having Node, Xcode/Android SDK, and a simulator ready for React Native.

## 2. Why This Matters for React Native Developers

React Native can feel editor-agnostic: VS Code + terminal often suffices. **Jetpack Compose development is centered on Android Studio** because it owns Gradle sync, SDK downloads, layout previews, Logcat, and the device manager. Without Studio (or a heavily customized alternative), you fight the toolchain instead of learning UI.

RN devs also underestimate disk space and first-time SDK downloads. Planning for ~10–15 GB avoids abandoned installs halfway through lesson 2.

## 3. React Native Mental Model

| RN setup piece | What you use it for |
|----------------|---------------------|
| Node.js + npm/yarn | JS runtime, CLI, Metro |
| Watchman (optional) | File watching |
| Xcode (iOS) | Simulator, signing |
| Android SDK (via Studio or CLI) | Emulator, build tools |
| VS Code / Cursor | Daily editing |

You run `npx react-native run-android` or `npx expo start` and fix environment issues from terminal output.

```bash
# RN: verify environment
node -v
npx react-native doctor
```

## 4. Jetpack Compose Mental Model

| Android setup piece | What you use it for |
|---------------------|---------------------|
| Android Studio | IDE, Gradle, emulator, previews |
| JDK (bundled with Studio) | Kotlin/Java compile |
| Android SDK Platform + Build-Tools | Compile against API level |
| Emulator system image | Virtual device |
| Device Manager | Create AVDs |

Studio’s **SDK Manager** and **Device Manager** are the control panel—like Xcode + `sdkmanager` combined.

```kotlin
// You will not run this yet — it is where Studio sends you after setup
// File → New → New Project → Empty Activity (Compose)
```

## 5. React Native vs Jetpack Compose Comparison

| Concern | React Native | Jetpack Compose |
|---------|--------------|-----------------|
| Primary IDE | Often VS Code/Cursor | Android Studio (strongly recommended) |
| SDK install | CLI, Homebrew, or Studio | Android Studio SDK Manager |
| Simulator | iOS Simulator / Android Emulator | Android Emulator (AVD) |
| Doctor command | `react-native doctor`, `expo-doctor` | SDK Manager + successful Gradle sync |
| Config files | `package.json`, `app.json` | `build.gradle.kts`, `AndroidManifest.xml` |
| First run friction | Metro port, JDK path | Gradle download, HAXM/ARM emulator image |

## 6. Code Practice Setup

### Install Android Studio

1. Download from [developer.android.com/studio](https://developer.android.com/studio).
2. Run the installer; choose **Standard** setup so it installs Android SDK, platform tools, and a recent emulator image.
3. On first launch, complete the setup wizard and let it download components (can take 15–40 minutes).

### SDK checklist (SDK Manager → SDK Platforms / SDK Tools)

- **SDK Platform:** latest stable (e.g. API 35) **and** at least one older target you will test (API 34 or 33).
- **SDK Tools:** Android SDK Build-Tools, Android Emulator, Android SDK Platform-Tools, Google Play system image (if offered in wizard).

### Emulator checklist (Device Manager)

1. **Device Manager** → **Create Device** → pick Pixel-class phone.
2. Select a system image with **Google Play** (easier for later lessons).
3. Finish and **Cold Boot** once to verify it starts.

### Optional: physical device

Enable **Developer options** → **USB debugging** on your Android phone. Studio should list it when plugged in.

**Package note for later:** when you create the practice app, use `com.example.rncomposeworkbook` or your own reverse-DNS id.

## 7. Copy-Paste Working Code

After Studio is installed, create a temporary **Empty Activity (Compose)** project (full steps in the next lesson), then use this **verification** `MainActivity` to prove the toolchain works:

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RnComposeWorkbookTheme

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RnComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    Column(
                        modifier = Modifier
                            .padding(innerPadding)
                            .padding(24.dp)
                    ) {
                        Text(
                            "Android Studio OK",
                            style = MaterialTheme.typography.headlineMedium
                        )
                        Text("SDK + Emulator ready for workbook")
                    }
                }
            }
        }
    }
}
```

If you have not created the project yet, complete Section 6 first, then return here—or do lesson `02-create-jetpack-compose-project.md` and paste this file.

## 8. How to Run

1. Open your Compose project in Android Studio.
2. **File → Sync Project with Gradle Files** (elephant icon) until sync succeeds.
3. Start an AVD from Device Manager, or connect a physical device.
4. Select the device in the toolbar dropdown.
5. Click **Run** ▶.
6. First build may take several minutes (Gradle downloads dependencies).

## 9. Expected Output

- Gradle build **BUILD SUCCESSFUL** in the Build window.
- App installs on emulator/device.
- Screen shows **Android Studio OK** and the subtitle line.
- **Logcat** shows no red `FATAL EXCEPTION` lines when the app opens.

## 10. Practice Task

1. Open **SDK Manager** and write down your installed **API level** and **Build-Tools** version (for your own notes).
2. Create one emulator; note its name (e.g. `Pixel_7_API_35`).
3. Run the verification `MainActivity` above.
4. Open **Logcat**, filter by your app package, and confirm the process started.
5. Screenshot the running app **and** Android Studio with the emulator visible (optional split) for proof.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste verification MainActivity or note "used default Studio template" if equivalent.


```

### What I Changed

- 
- 
- 

## 12. Screenshot Proof

**Filename:** `00-course-setup-01-android-studio-setup.png`

Capture the emulator showing **Android Studio OK** (or your equivalent verification text). Include enough of Studio’s toolbar to show the Run configuration succeeded.

## 13. Common Mistakes

- **Skipping emulator creation** — building succeeds but you have nowhere to run; create an AVD early.
- **Insufficient disk space** — SDK + emulator images fail silently or mid-download; free 15+ GB.
- **Wrong JDK** — let Studio use its embedded JDK; avoid pointing Gradle to a random system Java unless you know why.
- **Apple Silicon** — use **ARM64** system images for emulators, not x86-only images.
- **VPN/firewall blocking Gradle** — first sync fails; retry or configure proxy in Studio settings.
- **Pasting code before project exists** — Studio generates package and theme names; align imports with your project.

## 14. Summary

Android Studio is your RN-equivalent of “Node + simulator + build tools” in one product. Install with Standard setup, confirm SDK and emulator via Gradle sync and a tiny Compose screen, then move on to creating your single workbook practice project.
