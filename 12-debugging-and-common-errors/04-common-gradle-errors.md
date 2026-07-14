# Common Gradle Errors

## 1. Goal

Triage typical Gradle sync/build failures—missing plugins, kapt/Hilt, serialization plugin, dependency version conflicts—and know the fix workflow RN developers use less often because Metro hides native build.

## 2. Why This Matters for React Native Developers

RN `npx react-native run-android` runs Gradle under the hood, but errors often surface as vague red text. In Compose-first projects **you** own `build.gradle.kts`. Recognizing “Plugin not found”, “Duplicate class”, and kapt errors saves hours.

## 3. React Native Mental Model

```
FAILURE: Build failed with an exception.
* What went wrong: Could not resolve com.facebook.react:...
```

Fix: clean install, `cd android && ./gradlew clean`, align SDK.

## 4. Jetpack Compose Mental Model

```
Plugin [id: 'org.jetbrains.kotlin.plugin.serialization'] was not found
```

Fix: add plugin to version catalog / root `plugins` block with version.

## 5. React Native vs Jetpack Compose Comparison

| Issue | RN path | Compose app path |
|-------|---------|------------------|
| Dependency resolve | `android/build.gradle` | `libs.versions.toml` / `app/build.gradle.kts` |
| Clean build | `cd android && ./gradlew clean` | Android Studio Build → Clean |
| Native module link | autolinking | manual Gradle `implementation` |
| JDK errors | Gradle JVM setting | same Studio Settings |

## 6. Code Practice Setup

No code—document fixes. Reference workbook dependencies from networking/Hilt/Room lessons.

## 7. Copy-Paste Working Code

**Minimal working `app/build.gradle.kts` dependency block (reference):**

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("org.jetbrains.kotlin.plugin.serialization")
    id("com.google.dagger.hilt.android")
    id("kotlin-kapt")
}

dependencies {
    // Compose BOM, Retrofit, Room, Hilt — add as lessons require
    implementation("com.squareup.retrofit2:retrofit:2.11.0")
    implementation("androidx.room:room-runtime:2.6.1")
    kapt("androidx.room:room-compiler:2.6.1")
    implementation("com.google.dagger:hilt-android:2.52")
    kapt("com.google.dagger:hilt-compiler:2.52")
}
```

**`MainActivity.kt`** — log successful launch after Gradle fix:

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        Log.i("GradleDemo", "Build succeeded — MainActivity started")
        setContent {
            MaterialTheme {
                Text("Gradle build OK — check Logcat tag GradleDemo", Modifier.padding(24.dp))
            }
        }
    }
}
```

**Common fixes table:**

| Symptom | Likely fix |
|---------|------------|
| Plugin serialization not found | Add plugin id + version in root catalog |
| Duplicate class Gson/Moshi | One JSON library per Retrofit instance |
| Hilt processor errors | `@HiltAndroidApp`, kapt, correct package |
| minSdk lower than library requires | Raise `minSdk` in `defaultConfig` |
| JDK 21 vs Gradle | Match Android Studio recommended JDK |

## 8. How to Run

After any Gradle change: **File → Sync Project with Gradle Files**, then Run. If fail: **Build → Clean Project → Rebuild**.

## 9. Expected Output

Successful sync; Logcat `GradleDemo: Build succeeded`.

## 10. Practice Task

1. Intentionally remove serialization plugin, capture error, restore fix.
2. Run `./gradlew :app:dependencies` (in terminal) for one configuration—screenshot tree.
3. Map RN `android/` Gradle files to pure Compose project layout.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot successful Gradle sync or fixed Build output.

Save as: `screenshots/12-debugging/04-gradle-errors.png`

## 13. Common Mistakes

- **Changing random versions without BOM** — Compose version drift.
- **Applying kapt plugin twice** — remove duplicate
- **Ignoring “Sync Now” banner** — run sync after every Gradle edit
- **Offline mode with new deps** — disable Gradle offline

## 14. Summary

Gradle errors are part of native Android life—RN devs see them indirectly. Read the first actionable error line, sync, clean/rebuild, and verify plugins match dependencies (serialization, kapt, Hilt, Room). Keep a known-good `build.gradle.kts` snippet from workbook lessons as reference.
