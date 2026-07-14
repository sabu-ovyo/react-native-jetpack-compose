# Secure Storage Basics

## 1. Goal

Learn where **not** to store secrets (plain SharedPreferences/files) and introduce **EncryptedSharedPreferences** / Keystore concepts—Android equivalent of `expo-secure-store` or `react-native-keychain`.

## 2. Why This Matters for React Native Developers

Tokens and API keys in AsyncStorage are a common RN security mistake. Android offers hardware-backed Keystore and Jetpack Security crypto APIs. Workbook demo shows insecure vs secure approach with honest complexity notes.

## 3. React Native Mental Model

```javascript
import * as SecureStore from 'expo-secure-store';

await SecureStore.setItemAsync('token', jwt);
```

## 4. Jetpack Compose Mental Model

```kotlin
val masterKey = MasterKey.Builder(context)
    .setKeyScheme(MasterKey.KeyScheme.AES256_GCM)
    .build()

val securePrefs = EncryptedSharedPreferences.create(
    context, "secure_prefs", masterKey,
    EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
    EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM
)
securePrefs.edit().putString("token", jwt).apply()
```

## 5. React Native vs Jetpack Compose Comparison

| RN | Android |
|----|---------|
| SecureStore / Keychain | EncryptedSharedPreferences, Keystore |
| Biometric lock | `BiometricPrompt` + CryptoObject |
| Never in AsyncStorage | Never in plain SharedPreferences |
| Expo config | Gradle `security-crypto` |

## 6. Code Practice Setup

**Gradle:**

```kotlin
implementation("androidx.security:security-crypto:1.1.0-alpha06")
```

Demo in `MainActivity`—store fake token securely.

## 7. Copy-Paste Working Code

**`app/src/main/java/com/example/rncomposeworkbook/data/local/SecureTokenStore.kt`**

```kotlin
package com.example.rncomposeworkbook.data.local

import android.content.Context
import androidx.security.crypto.EncryptedSharedPreferences
import androidx.security.crypto.MasterKey

class SecureTokenStore(context: Context) {
    private val masterKey = MasterKey.Builder(context)
        .setKeyScheme(MasterKey.KeyScheme.AES256_GCM)
        .build()

    private val prefs = EncryptedSharedPreferences.create(
        context,
        "secure_workbook_prefs",
        masterKey,
        EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
        EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM
    )

    fun saveToken(token: String) {
        prefs.edit().putString("auth_token", token).apply()
    }

    fun readToken(): String? = prefs.getString("auth_token", null)

    fun clear() {
        prefs.edit().remove("auth_token").apply()
    }
}
```

**`MainActivity.kt`:**

```kotlin
@Composable
fun SecureStorageDemo() {
    val context = LocalContext.current
    val store = remember { SecureTokenStore(context) }
    var token by remember { mutableStateOf(store.readToken().orEmpty()) }

    Column(Modifier.padding(24.dp)) {
        Text("Secure Storage Basics")
        Text("Never store real secrets in Logcat or screenshots.")
        Text("Token present: ${if (token.isBlank()) "no" else "yes (hidden)"}")
        Button(onClick = {
            store.saveToken("demo-jwt-not-real-${System.currentTimeMillis()}")
            token = store.readToken().orEmpty()
        }) { Text("Save Demo Token") }
        Button(onClick = {
            store.clear()
            token = ""
        }) { Text("Clear") }
    }
}
```

## 8. How to Run

Save token, restart app—`readToken` still returns value. Clearing removes it. Do not log token value.

## 9. Expected Output

`Token present: yes (hidden)` after save; no after clear. Data encrypted at rest on supported devices.

## 10. Practice Task

1. Document why plain SharedPreferences is wrong for refresh tokens.
2. Read Android Keystore docs—one paragraph summary in practice log.
3. Compare Expo SecureStore API surface to `SecureTokenStore`.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot UI showing “token present: yes” without revealing token value.

Save as: `screenshots/11-storage/09-secure-storage.png`

## 13. Common Mistakes

- **JWT in Logcat** — security leak during debugging.
- **API keys in Git** — use remote config / backend proxy.
- **Assuming encryption on all emulators** — test on real device for Keystore behavior.
- **Using alpha crypto lib without checking release notes** — pin stable versions for production.

## 14. Summary

Sensitive values belong in encrypted storage (EncryptedSharedPreferences, Keystore)—not AsyncStorage-like plain prefs. RN SecureStore maps to these Android APIs. Workbook demo wraps a minimal secure token store; treat secrets carefully in logs and screenshots.
