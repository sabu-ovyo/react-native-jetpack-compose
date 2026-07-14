# Notifications Basics

## 1. Goal

Post a local notification from `MainActivity`—Android’s equivalent of `@notifee/react-native` or Expo notifications for simple alerts.

## 2. Why This Matters for React Native Developers

Push and local notifications on Android require **NotificationChannel** (API 26+), permission on API 33+, and `NotificationManager`. RN libraries create channels for you; native code makes channels explicit.

## 3. React Native Mental Model

```javascript
import notifee from '@notifee/react-native';

await notifee.displayNotification({
  title: 'Hello',
  body: 'From RN',
});
```

## 4. Jetpack Compose Mental Model

```kotlin
val channel = NotificationChannel(CHANNEL_ID, name, importance)
notificationManager.createNotificationChannel(channel)

val notification = NotificationCompat.Builder(context, CHANNEL_ID)
    .setContentTitle("Hello")
    .setContentText("From Compose")
    .setSmallIcon(R.drawable.ic_launcher_foreground)
    .build()

NotificationManagerCompat.from(context).notify(1, notification)
```

## 5. React Native vs Jetpack Compose Comparison

| RN | Android native |
|----|----------------|
| Library channel setup | `NotificationChannel` |
| Icon in JS config | `setSmallIcon` required |
| Permission | `POST_NOTIFICATIONS` API 33+ |
| FCM push | Firebase + `FirebaseMessagingService` |

## 6. Code Practice Setup

**Manifest:**

```xml
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```

Create channel in `Application.onCreate` or before first notify.

## 7. Copy-Paste Working Code

**`RnWorkbookApp.kt`:**

```kotlin
package com.example.rncomposeworkbook

import android.app.Application
import android.app.NotificationChannel
import android.app.NotificationManager
import android.os.Build

class RnWorkbookApp : Application() {
    override fun onCreate() {
        super.onCreate()
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            val channel = NotificationChannel(
                "workbook_demo",
                "Workbook Notifications",
                NotificationManager.IMPORTANCE_DEFAULT
            )
            val nm = getSystemService(NotificationManager::class.java)
            nm.createNotificationChannel(channel)
        }
    }
}
```

**`MainActivity.kt`:**

```kotlin
package com.example.rncomposeworkbook

import android.Manifest
import android.os.Build
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.rememberLauncherForActivityResult
import androidx.activity.compose.setContent
import androidx.activity.result.contract.ActivityResultContracts
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Button
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp
import androidx.core.app.NotificationCompat
import androidx.core.app.NotificationManagerCompat

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                NotificationDemo()
            }
        }
    }
}

@Composable
fun NotificationDemo() {
    val context = LocalContext.current

    val permissionLauncher = rememberLauncherForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { /* granted or not */ }

    Column(Modifier.padding(24.dp)) {
        Text("Notifications Basics")
        Button(onClick = {
            if (Build.VERSION.SDK_INT >= 33) {
                permissionLauncher.launch(Manifest.permission.POST_NOTIFICATIONS)
            }
            val notification = NotificationCompat.Builder(context, "workbook_demo")
                .setSmallIcon(android.R.drawable.ic_dialog_info)
                .setContentTitle("Workbook ping")
                .setContentText("Local notification from MainActivity")
                .build()
            NotificationManagerCompat.from(context).notify(1001, notification)
        }) {
            Text("Show Notification")
        }
    }
}
```

Register `android:name=".RnWorkbookApp"` in manifest.

## 8. How to Run

Tap **Show Notification**—shade shows notification (grant permission on API 33+ if prompted).

## 9. Expected Output

System notification: title **Workbook ping**, body **Local notification from MainActivity**.

## 10. Practice Task

1. Add action button on notification with `PendingIntent` back to app.
2. Use app icon for `setSmallIcon` from mipmap.
3. Compare Notifee channel API to `NotificationChannel` in notes.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot notification shade with your notification visible.

Save as: `screenshots/11-storage/07-notifications.png`

## 13. Common Mistakes

- **No channel on API 26+** — notification silently fails.
- **Missing small icon** — crash or ignored notification.
- **Not requesting POST_NOTIFICATIONS on API 33+** — notify blocked.
- **Calling notify without checking permission** — use `NotificationManagerCompat`.

## 14. Summary

Local notifications need a channel, builder, and icon—plus runtime permission on newer APIs. RN libraries wrap this; native Android shows each piece. Start local before adding FCM push.
