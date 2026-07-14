# React Native Developers to Learn Android Jetpack Compose

This workbook is for **React Native developers** who want to learn **Android Jetpack Compose**.

It teaches Compose by comparing each new idea to a React Native mental model you already know—components, props, state, effects, FlatList, navigation, Axios/`fetch`, and so on—so you are translating, not starting from zero.

## How you will learn

You will create **one Android Jetpack Compose project locally** (in Android Studio) and reuse that same project for practice tasks across topics. This repository is Markdown documentation only—no Android Studio project, Kotlin sources, or mini-app is included here.

Every topic will eventually include:

- Concept explanation
- React Native mental model
- Jetpack Compose mental model
- Comparison table
- Copy-paste Compose code
- How to run
- Practice task
- Practice area
- Screenshot proof

For now, each file is a short starter page. Expand topics one by one as you study.

## Recommended learning order

1. **Course setup** (`00-course-setup/`) — install tools, create your Compose project, learn how practice and screenshots work
2. **Kotlin basics** (`01-kotlin-basics-for-react-native-devs/`) — enough Kotlin to read and write Compose UI
3. **Android project basics** (`02-android-project-basics/`) — Gradle, Manifest, Logcat, emulators
4. **Compose UI basics** (`03-compose-ui-basics/`) — composables, Modifier, Material 3, preview
5. **State and recomposition** (`04-state-and-recomposition/`) — `remember`, effects, hoisting
6. **Layouts** (`05-layouts/`) — Column, Row, Box, Scaffold, scrolling
7. **Lists** (`06-lists-and-rendering/`) — LazyColumn, keys, list states
8. **Forms and inputs** (`07-forms-and-inputs/`) — TextField, validation, login practice
9. **Navigation** (`08-navigation/`) — NavHost, routes, bottom nav, back stack
10. **Networking** (`09-networking-and-api/`) — Retrofit, UI state, LazyColumn + API
11. **Architecture** (`10-architecture-basics/`) — MVVM, ViewModel, repository, simple clean architecture
12. **Storage and device features** (`11-storage-and-device-features/`) — DataStore, Room overview, permissions
13. **Debugging** (`12-debugging-and-common-errors/`) — Logcat, common errors, rebuild fixes
14. **Practice log** (`98-practice-log/`) — templates and checklists for ongoing study

Work through folders in number order. Inside a folder, follow the numbered file order.

---

## Topic index

### 00 — Course setup

| # | Topic | File |
|---|--------|------|
| 00 | How to Use This Workbook | [00-how-to-use-this-workbook.md](00-course-setup/00-how-to-use-this-workbook.md) |
| 01 | Android Studio Setup | [01-android-studio-setup.md](00-course-setup/01-android-studio-setup.md) |
| 02 | Create a Jetpack Compose Project | [02-create-jetpack-compose-project.md](00-course-setup/02-create-jetpack-compose-project.md) |
| 03 | Project Folder Structure | [03-project-folder-structure.md](00-course-setup/03-project-folder-structure.md) |
| 04 | How to Run the App | [04-how-to-run-app.md](00-course-setup/04-how-to-run-app.md) |
| 05 | How to Use Practice and Screenshots | [05-how-to-use-practice-and-screenshots.md](00-course-setup/05-how-to-use-practice-and-screenshots.md) |

### 01 — Kotlin basics for React Native developers

| # | Topic | File |
|---|--------|------|
| 01 | Kotlin vs TypeScript | [01-kotlin-vs-typescript.md](01-kotlin-basics-for-react-native-devs/01-kotlin-vs-typescript.md) |
| 02 | val / var vs const / let | [02-val-var-vs-const-let.md](01-kotlin-basics-for-react-native-devs/02-val-var-vs-const-let.md) |
| 03 | Kotlin Types vs TypeScript Types | [03-kotlin-types-vs-typescript-types.md](01-kotlin-basics-for-react-native-devs/03-kotlin-types-vs-typescript-types.md) |
| 04 | Null Safety vs Optional Values | [04-null-safety-vs-optional-values.md](01-kotlin-basics-for-react-native-devs/04-null-safety-vs-optional-values.md) |
| 05 | Functions in Kotlin | [05-functions-in-kotlin.md](01-kotlin-basics-for-react-native-devs/05-functions-in-kotlin.md) |
| 06 | Data Classes vs TypeScript Types | [06-data-classes-vs-typescript-types.md](01-kotlin-basics-for-react-native-devs/06-data-classes-vs-typescript-types.md) |
| 07 | Sealed Classes vs Union Types | [07-sealed-classes-vs-union-types.md](01-kotlin-basics-for-react-native-devs/07-sealed-classes-vs-union-types.md) |
| 08 | Lambdas vs Callback Functions | [08-lambdas-vs-callback-functions.md](01-kotlin-basics-for-react-native-devs/08-lambdas-vs-callback-functions.md) |
| 09 | Extension Functions | [09-extension-functions.md](01-kotlin-basics-for-react-native-devs/09-extension-functions.md) |
| 10 | Coroutines: Basic Introduction | [10-coroutines-basic-introduction.md](01-kotlin-basics-for-react-native-devs/10-coroutines-basic-introduction.md) |

### 02 — Android project basics

| # | Topic | File |
|---|--------|------|
| 01 | Android Project vs React Native Project | [01-android-project-vs-react-native-project.md](02-android-project-basics/01-android-project-vs-react-native-project.md) |
| 02 | Gradle Basics | [02-gradle-basics.md](02-android-project-basics/02-gradle-basics.md) |
| 03 | App Module and Package Name | [03-app-module-and-package-name.md](02-android-project-basics/03-app-module-and-package-name.md) |
| 04 | MainActivity Explained | [04-mainactivity-explained.md](02-android-project-basics/04-mainactivity-explained.md) |
| 05 | AndroidManifest Explained | [05-androidmanifest-explained.md](02-android-project-basics/05-androidmanifest-explained.md) |
| 06 | Resources Folder Explained | [06-resources-folder-explained.md](02-android-project-basics/06-resources-folder-explained.md) |
| 07 | Build Variants Basics | [07-build-variants-basics.md](02-android-project-basics/07-build-variants-basics.md) |
| 08 | Emulator and Device Debugging | [08-emulator-and-device-debugging.md](02-android-project-basics/08-emulator-and-device-debugging.md) |
| 09 | Logcat Basics | [09-logcat-basics.md](02-android-project-basics/09-logcat-basics.md) |
| 10 | Permissions Basics | [10-permissions-basics.md](02-android-project-basics/10-permissions-basics.md) |

### 03 — Compose UI basics

| # | Topic | File |
|---|--------|------|
| 01 | Compose vs React Native | [01-compose-vs-react-native.md](03-compose-ui-basics/01-compose-vs-react-native.md) |
| 02 | Composable Functions vs Components | [02-composable-functions-vs-components.md](03-compose-ui-basics/02-composable-functions-vs-components.md) |
| 03 | Text, Button, Image vs React Native Components | [03-text-button-image-vs-react-native-components.md](03-compose-ui-basics/03-text-button-image-vs-react-native-components.md) |
| 04 | Modifier vs style Prop | [04-modifier-vs-style-prop.md](03-compose-ui-basics/04-modifier-vs-style-prop.md) |
| 05 | Material 3 Basics | [05-material3-basics.md](03-compose-ui-basics/05-material3-basics.md) |
| 06 | Preview vs Fast Refresh | [06-preview-vs-fast-refresh.md](03-compose-ui-basics/06-preview-vs-fast-refresh.md) |
| 07 | Column, Row, Box vs View Layout | [07-column-row-box-vs-view-layout.md](03-compose-ui-basics/07-column-row-box-vs-view-layout.md) |
| 08 | Composable Parameters vs Props | [08-composable-parameters-vs-props.md](03-compose-ui-basics/08-composable-parameters-vs-props.md) |
| 09 | Reusable Composables | [09-reusable-composables.md](03-compose-ui-basics/09-reusable-composables.md) |
| 10 | Theme: Colors, Typography, Shapes | [10-theme-colors-typography-shapes.md](03-compose-ui-basics/10-theme-colors-typography-shapes.md) |

### 04 — State and recomposition

| # | Topic | File |
|---|--------|------|
| 01 | remember vs useState | [01-remember-vs-usestate.md](04-state-and-recomposition/01-remember-vs-usestate.md) |
| 02 | mutableStateOf vs State Setter | [02-mutablestateof-vs-state-setter.md](04-state-and-recomposition/02-mutablestateof-vs-state-setter.md) |
| 03 | Recomposition vs Re-render | [03-recomposition-vs-rerender.md](04-state-and-recomposition/03-recomposition-vs-rerender.md) |
| 04 | State Hoisting vs Lifting State Up | [04-state-hoisting-vs-lifting-state-up.md](04-state-and-recomposition/04-state-hoisting-vs-lifting-state-up.md) |
| 05 | derivedStateOf vs Derived Values | [05-derivedstateof-vs-derived-values.md](04-state-and-recomposition/05-derivedstateof-vs-derived-values.md) |
| 06 | LaunchedEffect vs useEffect | [06-launchedeffect-vs-useeffect.md](04-state-and-recomposition/06-launchedeffect-vs-useeffect.md) |
| 07 | SideEffect and DisposableEffect | [07-sideeffect-and-disposableeffect.md](04-state-and-recomposition/07-sideeffect-and-disposableeffect.md) |
| 08 | rememberSaveable vs Persisting UI State | [08-remembersaveable-vs-persisting-ui-state.md](04-state-and-recomposition/08-remembersaveable-vs-persisting-ui-state.md) |
| 09 | UI State Data Class | [09-ui-state-data-class.md](04-state-and-recomposition/09-ui-state-data-class.md) |
| 10 | Event Handling in Compose | [10-event-handling-in-compose.md](04-state-and-recomposition/10-event-handling-in-compose.md) |

### 05 — Layouts

| # | Topic | File |
|---|--------|------|
| 01 | Column, Row, Box vs Flexbox | [01-column-row-box-vs-flexbox.md](05-layouts/01-column-row-box-vs-flexbox.md) |
| 02 | Modifier: Padding, Margin, Size | [02-modifier-padding-margin-size.md](05-layouts/02-modifier-padding-margin-size.md) |
| 03 | Arrangement and Alignment | [03-arrangement-and-alignment.md](05-layouts/03-arrangement-and-alignment.md) |
| 04 | weight vs flex | [04-weight-vs-flex.md](05-layouts/04-weight-vs-flex.md) |
| 05 | Spacer vs Margin / Gap | [05-spacer-vs-margin-gap.md](05-layouts/05-spacer-vs-margin-gap.md) |
| 06 | Surface, Card, Scaffold | [06-surface-card-scaffold.md](05-layouts/06-surface-card-scaffold.md) |
| 07 | Safe Area vs System Bars | [07-safe-area-vs-system-bars.md](05-layouts/07-safe-area-vs-system-bars.md) |
| 08 | Scrollable Column | [08-scrollable-column.md](05-layouts/08-scrollable-column.md) |
| 09 | Responsive Layout Basics | [09-responsive-layout-basics.md](05-layouts/09-responsive-layout-basics.md) |
| 10 | ConstraintLayout Basics (Optional) | [10-constraintlayout-basics-optional.md](05-layouts/10-constraintlayout-basics-optional.md) |

### 06 — Lists and rendering

| # | Topic | File |
|---|--------|------|
| 01 | LazyColumn vs FlatList | [01-lazycolumn-vs-flatlist.md](06-lists-and-rendering/01-lazycolumn-vs-flatlist.md) |
| 02 | Items Rendering vs renderItem | [02-items-rendering-vs-renderitem.md](06-lists-and-rendering/02-items-rendering-vs-renderitem.md) |
| 03 | Key Handling | [03-key-handling.md](06-lists-and-rendering/03-key-handling.md) |
| 04 | List Item Composable | [04-list-item-composable.md](06-lists-and-rendering/04-list-item-composable.md) |
| 05 | Empty, Loading, and Error List States | [05-empty-loading-error-list-states.md](06-lists-and-rendering/05-empty-loading-error-list-states.md) |
| 06 | Pull to Refresh | [06-pull-to-refresh.md](06-lists-and-rendering/06-pull-to-refresh.md) |
| 07 | LazyRow vs Horizontal FlatList | [07-lazyrow-vs-horizontal-flatlist.md](06-lists-and-rendering/07-lazyrow-vs-horizontal-flatlist.md) |
| 08 | Grid List Basics | [08-grid-list-basics.md](06-lists-and-rendering/08-grid-list-basics.md) |
| 09 | List Performance Basics | [09-list-performance-basics.md](06-lists-and-rendering/09-list-performance-basics.md) |
| 10 | Clickable List Items | [10-clickable-list-items.md](06-lists-and-rendering/10-clickable-list-items.md) |

### 07 — Forms and inputs

| # | Topic | File |
|---|--------|------|
| 01 | TextField vs TextInput | [01-textfield-vs-textinput.md](07-forms-and-inputs/01-textfield-vs-textinput.md) |
| 02 | OutlinedTextField Basics | [02-outlinedtextfield-basics.md](07-forms-and-inputs/02-outlinedtextfield-basics.md) |
| 03 | Form State Management | [03-form-state-management.md](07-forms-and-inputs/03-form-state-management.md) |
| 04 | Basic Validation | [04-basic-validation.md](07-forms-and-inputs/04-basic-validation.md) |
| 05 | Keyboard Options | [05-keyboard-options.md](07-forms-and-inputs/05-keyboard-options.md) |
| 06 | Password Field | [06-password-field.md](07-forms-and-inputs/06-password-field.md) |
| 07 | Dropdowns and Selection | [07-dropdowns-and-selection.md](07-forms-and-inputs/07-dropdowns-and-selection.md) |
| 08 | Radio Buttons and Checkboxes | [08-radio-buttons-and-checkboxes.md](07-forms-and-inputs/08-radio-buttons-and-checkboxes.md) |
| 09 | Date Input Basics | [09-date-input-basics.md](07-forms-and-inputs/09-date-input-basics.md) |
| 10 | Simple Login Form Practice | [10-simple-login-form-practice.md](07-forms-and-inputs/10-simple-login-form-practice.md) |

### 08 — Navigation

| # | Topic | File |
|---|--------|------|
| 01 | Compose Navigation vs React Navigation | [01-compose-navigation-vs-react-navigation.md](08-navigation/01-compose-navigation-vs-react-navigation.md) |
| 02 | Install Navigation Compose | [02-install-navigation-compose.md](08-navigation/02-install-navigation-compose.md) |
| 03 | NavHost and NavController | [03-navhost-and-navcontroller.md](08-navigation/03-navhost-and-navcontroller.md) |
| 04 | Screen Routes | [04-screen-routes.md](08-navigation/04-screen-routes.md) |
| 05 | Passing Arguments | [05-passing-arguments.md](08-navigation/05-passing-arguments.md) |
| 06 | Bottom Navigation | [06-bottom-navigation.md](08-navigation/06-bottom-navigation.md) |
| 07 | Nested Navigation Basics | [07-nested-navigation-basics.md](08-navigation/07-nested-navigation-basics.md) |
| 08 | Back Stack Basics | [08-back-stack-basics.md](08-navigation/08-back-stack-basics.md) |
| 09 | Navigation with ViewModel | [09-navigation-with-viewmodel.md](08-navigation/09-navigation-with-viewmodel.md) |
| 10 | Common Navigation Mistakes | [10-common-navigation-mistakes.md](08-navigation/10-common-navigation-mistakes.md) |

### 09 — Networking and API

| # | Topic | File |
|---|--------|------|
| 01 | Networking Overview vs fetch / Axios | [01-networking-overview-vs-fetch-axios.md](09-networking-and-api/01-networking-overview-vs-fetch-axios.md) |
| 02 | Retrofit vs Axios Service | [02-retrofit-vs-axios-service.md](09-networking-and-api/02-retrofit-vs-axios-service.md) |
| 03 | OkHttp Basics | [03-okhttp-basics.md](09-networking-and-api/03-okhttp-basics.md) |
| 04 | Kotlinx Serialization or Moshi | [04-kotlinx-serialization-or-moshi.md](09-networking-and-api/04-kotlinx-serialization-or-moshi.md) |
| 05 | API Model Data Class | [05-api-model-data-class.md](09-networking-and-api/05-api-model-data-class.md) |
| 06 | Suspend Functions vs async / await | [06-suspend-functions-vs-async-await.md](09-networking-and-api/06-suspend-functions-vs-async-await.md) |
| 07 | Repository Pattern | [07-repository-pattern.md](09-networking-and-api/07-repository-pattern.md) |
| 08 | Loading, Success, Error UI State | [08-loading-success-error-ui-state.md](09-networking-and-api/08-loading-success-error-ui-state.md) |
| 09 | Render API Data in LazyColumn | [09-render-api-data-in-lazycolumn.md](09-networking-and-api/09-render-api-data-in-lazycolumn.md) |
| 10 | Basic POST Request | [10-basic-post-request.md](09-networking-and-api/10-basic-post-request.md) |
| 11 | Error Handling Basics | [11-error-handling-basics.md](09-networking-and-api/11-error-handling-basics.md) |
| 12 | API Service Clean Structure | [12-api-service-clean-structure.md](09-networking-and-api/12-api-service-clean-structure.md) |

### 10 — Architecture basics

| # | Topic | File |
|---|--------|------|
| 01 | Compose Architecture Overview | [01-compose-architecture-overview.md](10-architecture-basics/01-compose-architecture-overview.md) |
| 02 | MVVM for React Native Developers | [02-mvvm-for-react-native-developers.md](10-architecture-basics/02-mvvm-for-react-native-developers.md) |
| 03 | ViewModel vs Custom Hook | [03-viewmodel-vs-custom-hook.md](10-architecture-basics/03-viewmodel-vs-custom-hook.md) |
| 04 | StateFlow vs useState / Context | [04-stateflow-vs-usestate-context.md](10-architecture-basics/04-stateflow-vs-usestate-context.md) |
| 05 | Repository Pattern | [05-repository-pattern.md](10-architecture-basics/05-repository-pattern.md) |
| 06 | Use Case Layer Basics | [06-usecase-layer-basics.md](10-architecture-basics/06-usecase-layer-basics.md) |
| 07 | UI State Sealed Class | [07-ui-state-sealed-class.md](10-architecture-basics/07-ui-state-sealed-class.md) |
| 08 | Dependency Injection Intro | [08-dependency-injection-intro.md](10-architecture-basics/08-dependency-injection-intro.md) |
| 09 | Hilt Basics | [09-hilt-basics.md](10-architecture-basics/09-hilt-basics.md) |
| 10 | Feature Folder Structure | [10-feature-folder-structure.md](10-architecture-basics/10-feature-folder-structure.md) |
| 11 | Clean Architecture: Simple Version | [11-clean-architecture-simple-version.md](10-architecture-basics/11-clean-architecture-simple-version.md) |
| 12 | Screen State / Event Pattern | [12-screen-state-event-pattern.md](10-architecture-basics/12-screen-state-event-pattern.md) |

### 11 — Storage and device features

| # | Topic | File |
|---|--------|------|
| 01 | SharedPreferences vs AsyncStorage | [01-sharedpreferences-vs-asyncstorage.md](11-storage-and-device-features/01-sharedpreferences-vs-asyncstorage.md) |
| 02 | DataStore Basics | [02-datastore-basics.md](11-storage-and-device-features/02-datastore-basics.md) |
| 03 | Room Database Basics | [03-room-database-basics.md](11-storage-and-device-features/03-room-database-basics.md) |
| 04 | Permissions Basics | [04-permissions-basics.md](11-storage-and-device-features/04-permissions-basics.md) |
| 05 | Camera and Gallery Introduction | [05-camera-gallery-introduction.md](11-storage-and-device-features/05-camera-gallery-introduction.md) |
| 06 | Location Basics | [06-location-basics.md](11-storage-and-device-features/06-location-basics.md) |
| 07 | Notifications Basics | [07-notifications-basics.md](11-storage-and-device-features/07-notifications-basics.md) |
| 08 | File Storage Basics | [08-file-storage-basics.md](11-storage-and-device-features/08-file-storage-basics.md) |
| 09 | Secure Storage Basics | [09-secure-storage-basics.md](11-storage-and-device-features/09-secure-storage-basics.md) |
| 10 | Platform-Specific Thinking | [10-platform-specific-thinking.md](11-storage-and-device-features/10-platform-specific-thinking.md) |

### 12 — Debugging and common errors

| # | Topic | File |
|---|--------|------|
| 01 | Logcat vs console.log | [01-logcat-vs-console-log.md](12-debugging-and-common-errors/01-logcat-vs-console-log.md) |
| 02 | Common Kotlin Errors | [02-common-kotlin-errors.md](12-debugging-and-common-errors/02-common-kotlin-errors.md) |
| 03 | Common Compose Errors | [03-common-compose-errors.md](12-debugging-and-common-errors/03-common-compose-errors.md) |
| 04 | Common Gradle Errors | [04-common-gradle-errors.md](12-debugging-and-common-errors/04-common-gradle-errors.md) |
| 05 | Common Emulator Errors | [05-common-emulator-errors.md](12-debugging-and-common-errors/05-common-emulator-errors.md) |
| 06 | Recomposition Debugging | [06-recomposition-debugging.md](12-debugging-and-common-errors/06-recomposition-debugging.md) |
| 07 | Network Debugging | [07-network-debugging.md](12-debugging-and-common-errors/07-network-debugging.md) |
| 08 | Preview Errors | [08-preview-errors.md](12-debugging-and-common-errors/08-preview-errors.md) |
| 09 | App Crash: Reading the Stack Trace | [09-app-crash-reading-stacktrace.md](12-debugging-and-common-errors/09-app-crash-reading-stacktrace.md) |
| 10 | Clean, Rebuild, and Cache Fixes | [10-clean-rebuild-cache-fixes.md](12-debugging-and-common-errors/10-clean-rebuild-cache-fixes.md) |

### 98 — Practice log

| # | Topic | File |
|---|--------|------|
| — | Practice Log Template | [practice-log-template.md](98-practice-log/practice-log-template.md) |
| — | Screenshot Naming Guide | [screenshot-naming-guide.md](98-practice-log/screenshot-naming-guide.md) |
| — | Daily Learning Log Template | [daily-learning-log-template.md](98-practice-log/daily-learning-log-template.md) |
| — | Topic Completion Checklist | [topic-completion-checklist.md](98-practice-log/topic-completion-checklist.md) |

---

## Repository layout

```txt
react-native-jetpack-compose-workbook/
├── README.md
├── 00-course-setup/
├── 01-kotlin-basics-for-react-native-devs/
├── 02-android-project-basics/
├── 03-compose-ui-basics/
├── 04-state-and-recomposition/
├── 05-layouts/
├── 06-lists-and-rendering/
├── 07-forms-and-inputs/
├── 08-navigation/
├── 09-networking-and-api/
├── 10-architecture-basics/
├── 11-storage-and-device-features/
├── 12-debugging-and-common-errors/
└── 98-practice-log/
```

Start with [How to Use This Workbook](00-course-setup/00-how-to-use-this-workbook.md).
