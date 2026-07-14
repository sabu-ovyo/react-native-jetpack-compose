# Network Debugging

## 1. Goal

Debug HTTP calls with OkHttp logging, Logcat filters, and emulator network checks—Android equivalent of flipping on Axios interceptors and inspecting Metro/network tabs.

## 2. Why This Matters for React Native Developers

When API data is wrong in RN you log responses in JS. In Compose the chain is ViewModel → Repository → OkHttp—trace each layer in Logcat with consistent tags and OkHttp `BODY` logs (debug only).

## 3. React Native Mental Model

```javascript
axios.interceptors.response.use((res) => {
  console.log('STATUS', res.status, res.data);
  return res;
});
```

## 4. Jetpack Compose Mental Model

```kotlin
HttpLoggingInterceptor.Level.BODY // Logcat tag OkHttp
Log.d("PostsVM", "State -> Loading")
Log.d("PostsRepo", "Fetching posts")
```

## 5. React Native vs Jetpack Compose Comparison

| RN | Android |
|----|---------|
| Metro network tab (limited) | OkHttp Logcat BODY |
| Flipper network plugin | Android Studio Network Inspector |
| `fetch` error message | `IOException`, `HttpException` + mapper |
| CORS N/A on device | Still need INTERNET permission |

## 6. Code Practice Setup

Reuse `createWorkbookOkHttpClient()` with logging + `PostsViewModel` from networking section.

## 7. Copy-Paste Working Code

**`MainActivity.kt`:**

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import android.util.Log
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Button
import androidx.compose.material3.CircularProgressIndicator
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.collectAsState
import androidx.compose.runtime.getValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.lifecycle.viewmodel.compose.viewModel
import com.example.rncomposeworkbook.feature.posts.PostsViewModel
import com.example.rncomposeworkbook.ui.common.UiState

private const val TAG = "NetworkDebug"

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                NetworkDebugScreen()
            }
        }
    }
}

@Composable
fun NetworkDebugScreen(viewModel: PostsViewModel = viewModel()) {
    val uiState by viewModel.uiState.collectAsState()

    Column(Modifier.padding(16.dp)) {
        Text("Network Debugging")
        Text("Logcat tags: $TAG, OkHttp, OkHttpBody")
        Button(onClick = {
            Log.d(TAG, "User tapped refresh — watch OkHttp logs next")
            viewModel.refresh()
        }) { Text("Refresh Posts") }

        when (val s = uiState) {
            is UiState.Loading -> CircularProgressIndicator()
            is UiState.Success -> Text("Loaded ${s.data.size} posts — see OkHttp BODY")
            is UiState.Error -> Text("Error: ${s.message}")
        }
    }
}
```

**Logcat filter recipe:**

```
tag:NetworkDebug | tag:OkHttp | tag:OkHttpBody
```

**Android Studio:** View → Tool Windows → **App Inspection → Network Inspector** (API 26+).

## 8. How to Run

Tap refresh with Logcat open. Confirm request URL, headers, JSON body, response code.

## 9. Expected Output

OkHttp logs full transaction; UI shows count or mapped error; `NetworkDebug` logs user actions.

## 10. Practice Task

1. Break base URL temporarily—capture `UnknownHostException` trace.
2. Return HTTP 404 endpoint—map error string in UI.
3. Compare Charles/Proxyman usage to RN device proxy setup.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot Logcat with OkHttp BODY lines + app UI.

Save as: `screenshots/12-debugging/07-network-debugging.png`

## 13. Common Mistakes

- **Logging BODY in production** — PII and token leak risk.
- **Debugging without INTERNET permission** — misleading errors.
- **Only watching UI, not Logcat** — exception swallowed in ViewModel.
- **Chucker missing in debug** — optional library; OkHttp logging enough for workbook.

## 14. Summary

Network debugging = OkHttp logs + tagged ViewModel/repository logs + Network Inspector. RN devs replace `console.log(response)` with Logcat filters. Always verify permission, URL, and error mapper when data does not appear.
