# Navigation with ViewModel

## 1. Goal

Learn how navigation events and screen state interact with ViewModels—the Compose/Android equivalent of moving data fetching off screens while keeping navigation in the UI layer.

## 2. Why This Matters for React Native Developers

In RN you might use React Query in screens and call `navigation.navigate` after success. Android MVVM typically keeps navigation as a one-shot UI event from ViewModel via `SharedFlow`/`Channel`, while state lives in `StateFlow`—similar to separating side effects from render state.

## 3. React Native Mental Model

```tsx
function LoginScreen({ navigation }) {
  const { login, loading, error } = useAuth();

  const handleSubmit = async () => {
    const ok = await login(email, password);
    if (ok) navigation.replace("Home");
  };
}
```

Or global auth state triggers navigation in root navigator.

## 4. Jetpack Compose Mental Model

```kotlin
class LoginViewModel : ViewModel() {
    private val _uiState = MutableStateFlow(LoginUiState())
    val uiState = _uiState.asStateFlow()

    private val _navEvent = Channel<NavEvent>()
    val navEvent = _navEvent.receiveAsFlow()

    fun onLoginSuccess() { viewModelScope.launch { _navEvent.send(NavEvent.GoHome) } }
}

// In composable:
LaunchedEffect(Unit) {
    viewModel.navEvent.collect { event ->
        when (event) { NavEvent.GoHome -> navController.navigate("home") { popUpTo("login") { inclusive = true } } }
    }
}
```

Navigation stays in composable; ViewModel emits events.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native | Navigation + ViewModel |
|---|---|---|
| Screen state | useState / hook state | `StateFlow` + `collectAsStateWithLifecycle` |
| Side-effect navigation | In handler after await | `Channel`/`SharedFlow` nav events |
| Data survival rotation | State lost unless persisted | ViewModel survives config change |
| Auth gate | Conditional navigator render | Nav graph start destination switch |
| Params to VM | route.params | `SavedStateHandle` / nav args |
| Testing navigation | Mock navigation prop | Test ViewModel events without NavController |

## 6. Code Practice Setup

- **File:** Replace `MainActivity.kt` (ViewModel included in same file for workbook paste simplicity).
- **Package:** `com.example.rncomposeworkbook`.
- **Gradle dependencies:**

  ```kotlin
  implementation("androidx.navigation:navigation-compose:2.8.4")
  implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.8.7")
  ```

- **Action:** Sync Gradle, paste Section 7, **Run**.

## 7. Copy-Paste Working Code

**File: `MainActivity.kt`** — Login ViewModel emits navigation event; NavHost reacts in LaunchedEffect.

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
import androidx.compose.material3.Button
import androidx.compose.material3.CircularProgressIndicator
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.getValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.lifecycle.ViewModel
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import androidx.lifecycle.viewModelScope
import androidx.lifecycle.viewmodel.compose.viewModel
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.compose.rememberNavController
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme
import kotlinx.coroutines.channels.Channel
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.receiveAsFlow
import kotlinx.coroutines.flow.update
import kotlinx.coroutines.launch

sealed interface LoginNavEvent {
    data object GoHome : LoginNavEvent
}

data class LoginUiState(
    val email: String = "",
    val password: String = "",
    val loading: Boolean = false,
    val error: String? = null
)

class LoginViewModel : ViewModel() {
    private val _uiState = MutableStateFlow(LoginUiState())
    val uiState = _uiState.asStateFlow()

    private val _navEvents = Channel<LoginNavEvent>(Channel.BUFFERED)
    val navEvents = _navEvents.receiveAsFlow()

    fun onEmailChange(value: String) = _uiState.update { it.copy(email = value, error = null) }
    fun onPasswordChange(value: String) = _uiState.update { it.copy(password = value, error = null) }

    fun login() {
        viewModelScope.launch {
            _uiState.update { it.copy(loading = true, error = null) }
            delay(1000)
            val state = _uiState.value
            if (state.email == "demo@test.com" && state.password == "pass") {
                _uiState.update { it.copy(loading = false) }
                _navEvents.send(LoginNavEvent.GoHome)
            } else {
                _uiState.update { it.copy(loading = false, error = "Invalid credentials") }
            }
        }
    }
}

object VmNavRoutes {
    const val LOGIN = "vm_login"
    const val HOME = "vm_home"
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                NavigationViewModelDemoApp()
            }
        }
    }
}

@Composable
fun NavigationViewModelDemoApp() {
    val navController = rememberNavController()
    val loginViewModel: LoginViewModel = viewModel()

    LaunchedEffect(loginViewModel) {
        loginViewModel.navEvents.collect { event ->
            when (event) {
                LoginNavEvent.GoHome -> {
                    navController.navigate(VmNavRoutes.HOME) {
                        popUpTo(VmNavRoutes.LOGIN) { inclusive = true }
                    }
                }
            }
        }
    }

    Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
        NavHost(
            navController = navController,
            startDestination = VmNavRoutes.LOGIN,
            modifier = Modifier.padding(innerPadding)
        ) {
            composable(VmNavRoutes.LOGIN) {
                LoginRoute(viewModel = loginViewModel)
            }
            composable(VmNavRoutes.HOME) {
                HomeAfterLoginScreen()
            }
        }
    }
}

@Composable
fun LoginRoute(viewModel: LoginViewModel) {
    val state by viewModel.uiState.collectAsStateWithLifecycle()

    Column(
        modifier = Modifier.fillMaxSize().padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp, Alignment.CenterVertically)
    ) {
        Text("Navigation + ViewModel", style = MaterialTheme.typography.headlineSmall)
        Text("VM emits event — composable navigates", style = MaterialTheme.typography.bodyMedium)
        OutlinedTextField(
            value = state.email,
            onValueChange = viewModel::onEmailChange,
            label = { Text("Email") },
            modifier = Modifier.fillMaxWidth(),
            singleLine = true
        )
        OutlinedTextField(
            value = state.password,
            onValueChange = viewModel::onPasswordChange,
            label = { Text("Password") },
            modifier = Modifier.fillMaxWidth(),
            singleLine = true
        )
        state.error?.let { Text(it, color = MaterialTheme.colorScheme.error) }
        Button(
            onClick = viewModel::login,
            enabled = !state.loading,
            modifier = Modifier.fillMaxWidth()
        ) {
            if (state.loading) CircularProgressIndicator(strokeWidth = 2.dp)
            else Text("Login")
        }
        Text("demo@test.com / pass", style = MaterialTheme.typography.bodySmall)
    }
}

@Composable
fun HomeAfterLoginScreen() {
    Column(
        modifier = Modifier.fillMaxSize().padding(24.dp),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text("Home", style = MaterialTheme.typography.headlineMedium)
        Text("Login screen removed from back stack", style = MaterialTheme.typography.bodyLarge)
    }
}
```

## 8. How to Run

1. Add both Gradle dependencies, sync.
2. Paste code, run.
3. Login with `demo@test.com` / `pass`.
4. Home appears; system back exits app (login popped).

## 9. Expected Output

Login form driven by ViewModel state. Successful login navigates to Home via event collection. Invalid login shows error without navigation.

## 10. Practice Task

Move `LoginViewModel` to its own file in a real project. Add `GoBack` event. Use `SavedStateHandle` to read optional `"redirect"` argument. Compare with RN pattern of conditional root navigator on auth token.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified MainActivity.kt or relevant composables here.
```

### What I Changed

- 

## 12. Screenshot Proof

Capture Home screen after successful ViewModel-triggered login.

Suggested filename: `08-09-navigation-with-viewmodel.png`

## 13. Common Mistakes

- **NavController inside ViewModel:** Anti-pattern—Android context leak; use events.
- **Collecting nav events without LaunchedEffect:** Events missed or collected multiple times.
- **Not clearing login from stack:** User can back into login after auth—use `popUpTo inclusive`.
- **ViewModel scoped wrong:** Use same activity scope or nav graph scope deliberately.

## 14. Summary

ViewModels hold form/state and emit navigation events; composables with `NavController` execute them—parallel to RN hooks triggering `navigation` after async work, but with clearer separation. Use `StateFlow` for UI, `Channel` for one-shot nav, and keep NavController out of ViewModels.
