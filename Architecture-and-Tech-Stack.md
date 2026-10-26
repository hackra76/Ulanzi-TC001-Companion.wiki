# Architecture & Technology Stack 🏗️

The **Ulanzi TC001 Companion** Android app follows modern Android development best practices recommended by Google:

---

## 🏛️ Architectural Overview

```
┌────────────────────────────────────────────────────────┐
│                   UI Layer (Compose)                   │
│         MainScreen (Scaffold + NavigationBar)          │
│       Dashboard | Controls | Media | Alerts | Setup    │
└───────────────────────────▲────────────────────────────┘
                            │ StateFlow<MainScreenUiState>
┌───────────────────────────┴────────────────────────────┐
│                  MainScreenViewModel                   │
│           MVI / MVVM State Aggregation & Actions       │
└───────▲───────────────────▲────────────────────▲───────┘
        │                   │                    │
┌───────┴────────┐  ┌───────┴────────┐   ┌───────┴────────┐
│   Repository   │  │ Notification   │   │   Media Sync   │
│  (DataRepository│  │ Settings Mgr   │   │    Manager     │
└───────▲────────┘  └───────▲────────┘   └───────▲────────┘
        │                   │                    │
┌───────┴────────┐  ┌───────┴────────┐   ┌───────┴────────┐
│ UlanziApiClient│  │  Notification  │   │  MediaSession  │
│(OkHttp/REST API│  │Listener Service│   │    Manager     │
└────────────────┘  └────────────────┘   └────────────────┘
```

---

## 🛠️ Technology Stack

- **Kotlin 2.3.20**: Strong typing, coroutines, and null-safety.
- **Jetpack Compose (BOM 2026.03.01)**: Modern declarative UI toolkit.
- **Material 3**: Material Design tokens, dynamic color support, tactile elevated cards, and navigation bars.
- **Kotlinx Coroutines & StateFlow (1.10.2)**: Reactive asynchronous event streaming and UI state binding.
- **Jetpack DataStore Preferences (1.1.1)**: Asynchronous, transactional key-value persistence replacing legacy SharedPreferences.
- **OkHttp (4.12.0)**: Connection pooling, low latency HTTP/1.1 calls, and probing timeouts.
- **Kotlinx Serialization (1.8.0)**: High performance JSON encoding/decoding.

---

## 🧪 Unit Testing Strategy

The app includes unit test coverage with Kotlin Test Builders:
- `UnconfinedTestDispatcher`: Deterministic immediate execution of `viewModelScope.launch` jobs in JVM unit tests.
- `FakeUlanziRepository`: In-memory test doubles recording API calls (`controlTimer`, `controlScreensaver`, `saveSettings`, etc.).
- In-memory `DevicePreferencesManager` constructor avoiding Android Context / Looper dependencies on JVM test runners.
