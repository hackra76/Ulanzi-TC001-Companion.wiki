# Web Portal Parity & Replacement Guide 🌐🔄📱

The **Ulanzi TC001 Companion** Android app is designed as a **complete, 100% standalone replacement for the ESP32 web portal**. Every control, configuration form, and hardware action available in the clock's web interface is mapped directly to a native Android Material 3 component.

---

## 📊 Comprehensive Feature Mapping

| Clock Web Portal Element | Android Companion App Location | REST API Endpoint | Protocol & Method |
| :--- | :--- | :--- | :--- |
| **Live Matrix View** | Tab 1 (`Live Matrix`): `LiveMatrixCard` | `/api/display` | `GET` (JSON 8×32 hex array) |
| **Indoor Temperature & Humidity** | Tab 1 (`Live Matrix`): `TelemetryDeckCard` | `/status` | `GET` (JSON: `temperature_in`, `humidity_in`) |
| **Battery Voltage & Gauge** | Tab 1 (`Live Matrix`): `TelemetryDeckCard` | `/status` | `GET` (JSON: `battery_volts`, `battery_pct`) |
| **Wi-Fi Signal Strength (RSSI)** | Tab 1 (`Live Matrix`): `TelemetryDeckCard` | `/status`, `/api/wifi` | `GET` (JSON: `rssi`, `ssid`) |
| **LDR Sensor Value** | Tab 1 (`Live Matrix`): `TelemetryDeckCard` | `/status` | `GET` (JSON: `ldr_raw`) |
| **Screen Selection Buttons** | Tab 1 (`Live Matrix`): `ScreenSwitcherCard` | `/api/screen?set={0-8}` | `GET` (JSON response) |
| **Carousel Auto-Rotate Switch** | Tab 1 (`Live Matrix`): `ScreenSwitcherCard` | `/api/screen?auto={0\|1}` | `GET` |
| **Next / Prev Screen Buttons** | Tab 1 (`Live Matrix`): `ScreenSwitcherCard` | `/api/screen?set={n}` | `GET` |
| **Countdown Timer Start/Pause/Reset** | Tab 2 (`Controls`): `TimerDeckCard` | `/api/timer?action={...}` | `GET` |
| **Stopwatch Mode** | Tab 2 (`Controls`): `TimerDeckCard` | `/api/timer?action=start&mode=stopwatch` | `GET` |
| **Screensaver Style & Timeout** | Tab 2 (`Controls`): `ScreensaverDeckCard` | `/api/screensaver?style={0-4}` | `GET` |
| **Screensaver Trigger / Exit** | Tab 2 (`Controls`): `ScreensaverDeckCard` | `/api/screensaver?action={start\|stop}` | `GET` |
| **LDR Auto-Brightness Toggle** | Tab 5 (`Hardware Setup`): Section 1 | `/save` (`auto_bri=0\|1`) | `POST` (Form body) |
| **Daytime & Nighttime Brightness** | Tab 5 (`Hardware Setup`): Section 1 | `/save` (`day_bri={0-100}&night_bri={0-100}`) | `POST` (Form body) |
| **Carousel Interval (3–30s)** | Tab 5 (`Hardware Setup`): Section 2 | `/save` (`rotate_sec={3-30}`) | `POST` (Form body) |
| **Transition FX (None, Slide, Fade)** | Tab 5 (`Hardware Setup`): Section 2 | `/save` (`transition_fx={0-2}`) | `POST` (Form body) |
| **Carousel Screen Rotation Mask** | Tab 5 (`Hardware Setup`): Section 2 | `/save` (`carousel_mask={1-127}`) | `POST` (Form body) |
| **Timezone POSIX String** | Tab 5 (`Hardware Setup`): Section 3 | `/save` (`timezone={string}`) | `POST` (Form body) |
| **24-Hour / 12-Hour Format** | Tab 5 (`Hardware Setup`): Section 3 | `/save` (`time_format=24\|12`) | `POST` (Form body) |
| **NTP Server Hostname** | Tab 5 (`Hardware Setup`): Section 3 | `/save` (`ntp_server={host}`) | `POST` (Form body) |
| **Weather City & API Key** | Tab 5 (`Hardware Setup`): Section 4 | `/save` (`city={name}&weather_key={key}`) | `POST` (Form body) |
| **Crypto Symbol & Currency** | Tab 5 (`Hardware Setup`): Section 4 | `/save` (`crypto_symbol={sym}&crypto_currency={curr}`) | `POST` (Form body) |
| **YouTube Channel ID & API Key** | Tab 5 (`Hardware Setup`): Section 4 | `/save` (`yt_channel={id}`) | `POST` (Form body) |
| **Multi-Network Wi-Fi Slots 0–3** | Tab 5 (`Hardware Setup`): Section 5 | `/api/wifi`, `/save` (`slot={0-3}&ssid={...}&pass={...}`) | `GET` & `POST` |
| **Switch Wi-Fi Slot** | Tab 5 (`Hardware Setup`): Section 5 | `/api/wifi?connect={0-3}` | `GET` |
| **Hardware Reboot** | Top Bar & Tab 5: Reboot Action | `/reboot` | `POST` |

---

## 🌟 Advantages of the Android App over the Web Portal

1. **Zero-Config Discovery**: No need to type IP addresses or check DHCP router tables; mDNS and subnet scanning discover clocks automatically.
2. **Persistent Auto-Reconnect**: App reconnects to your last clock on launch using Android Jetpack DataStore Preferences.
3. **Android System Notification Forwarding**: Forwards incoming phone calls, WhatsApp, Telegram, calendar events, and apps to the clock display in real time.
4. **Live Spotify / Music Broadcaster**: Displays currently playing tracks, artist names, and progress bar with interactive playback transport controls.
5. **Modern Material 3 UX**: Haptic feedback, dark mode, smooth animations, responsive sliders, and categorized navigation tabs.
