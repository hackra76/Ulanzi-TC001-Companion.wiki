# Ulanzi TC001 Companion - User Guide 📖

This guide details all features, controls, and configurations available in the **Ulanzi TC001 Companion** Android app.

---

## 1. Top Bar & Device Connection

The top app bar gives you persistent access to device status and emergency actions from any tab:

- **Connection Dot**: 
  - 🟢 **Green**: Connected to clock (`IP address` displayed).
  - 🟡 **Yellow**: Connecting or handshake in progress.
  - 🔴 **Red / Grey**: Offline or disconnected.
- **Top Bar Actions**:
  - 🔄 **Refresh Button**: Forces an immediate poll of hardware telemetry and the live 32×8 matrix stream.
  - 🔁 **Reboot Button**: Triggers an alert confirmation to remotely reboot the clock hardware via `/reboot`.
  - ⏻ **Disconnect Button**: Closes the connection and stops the background polling loop.

---

## 2. Tab 1: Live Matrix & Telemetry (`Live Matrix`)

### Live 32×8 NeoPixel Stream
- Live mirror of every pixel rendered on the clock display.
- High-contrast visual simulation matching NeoPixel RGB LEDs.
- Tap the refresh button to trigger an instant snapshot from `/api/display`.

### Real-Time Telemetry Deck
- **TEMP**: Sensirion SHT30 indoor temperature in `°C`.
- **HUMIDITY**: Indoor relative humidity in `%`.
- **BATTERY**: Live battery gauge percentage with voltage readout (e.g. `4.14V`).
- **WI-FI RSSI**: Received signal strength in `dBm` and active SSID name.
- **LDR SENSOR**: Raw onboard light-dependent resistor sensor reading.
- **ACTIVE APP**: Currently displaying application name and slot index.

### Rapid Screen Switcher
- **Auto-Rotate Switch**: Toggle automatic carousel rotation on or off.
- **Step Buttons**: Instant `◀ Previous Screen` and `Next Screen ▶` navigation.
- **9 Screen Chips**:
  - `0`: Clock
  - `1`: Weather
  - `2`: Crypto
  - `3`: YouTube
  - `4`: Battery
  - `5`: Ambient SHT30
  - `6`: Timer
  - `7`: Screensaver
  - `8`: Wi-Fi Roaming

---

## 3. Tab 2: Hardware Controls & Screensavers (`Controls`)

### Hardware Timer & Stopwatch
- **Mode Selector**: Choose between **Countdown Mode** and **Stopwatch Mode**.
- **Digital LED Readout**: Glowing retro-futuristic monospace digital clock showing active target or elapsed time.
- **Quick Presets**: Single-tap chips for `1m`, `3m`, `5m`, `10m`, `15m`, and `25m (Pomodoro)`.
- **Tactile Buttons**: `▶ Start`, `⏸ Pause`, and `↺ Reset`.

### Ambient Screensaver Engine
- **5 Visual Styles**:
  1. Matrix Rain 🟢 (Style 0)
  2. Starfield ✨ (Style 1)
  3. Fire Flames 🔥 (Style 2)
  4. Retro Clock ⏳ (Style 3)
  5. Plasma Flow 🌊 (Style 4)
- **Idle Activation Timeout**: Configure auto-trigger idle timeout (`1m`, `3m`, `5m`, `10m`, `15m`, `30m`).
- **Immediate Controls**: `▶ Start Screensaver` and `⏹ Exit Screensaver`.

---

## 4. Tab 3: Media Sync & Spotify Broadcaster (`Media Sync`)

- **Broadcast Service Toggle**: Enables or disables background media session tracking.
- **Now Playing Card**:
  - Live track title and artist name.
  - Live progress percentage and dynamic progress bar with Spotify green accents.
  - Interactive playback transport controls: Previous (`⏮`), Play (`▶`), Pause (`⏸`), Next (`⏭`), and Force Push (`⚡ Push`).
- **Refresh Interval**: Select update frequency (`3s Fast`, `5s Balanced`, `10s Eco`).
- **Marquee Text Format**: Choose between `Title • Artist` and `Artist - Title`.
- **Clear on Pause**: Automatically clears clock matrix when music stops.

---

## 5. Tab 4: Push Alerts & Notifications (`Push Alerts`)

### Android Notification Forwarding Service
- **Status Switch**: Enable or disable the background `NotificationListenerService`.
- **Active Categories**: Toggle forwarding for `Incoming Calls`, `Messaging / Chat`, `Calendar Events`, and `Other Apps`.
- **Acoustic Buzzer Chime**: Choose chime melody (`0: Silent`, `1: Beep`, `2: Chime`, `3: Alarm`).
- **Suppress Ongoing**: Automatically ignores music player playback notifications, downloads, and persistent alarms.
- **Event Log Stream**: Live ticker displaying recently forwarded notifications with delivery status badges.

### Manual Push Alert Tester
- Enter any custom message text.
- Pick from 8 standard 8×8 pixel icons (`bell`, `mail`, `clock`, `spotify`, `heart`, `warning`, `wifi`, `flame`).
- Send instant notification to clock display with acoustic chime.

---

## 6. Tab 5: Hardware Setup & EEPROM Deck (`Hardware Setup`)

This deck serves as the **100% full replacement for the clock's web interface**, allowing all persistent settings to be adjusted and committed to hardware flash:

1. **Illumination & Auto-Brightness**:
   - LDR ambient auto-brightness toggle.
   - Daytime brightness slider (`0–100%`).
   - Nighttime brightness slider (`0–100%`).
2. **Carousel & Screen Transitions**:
   - Auto-rotate carousel toggle.
   - Carousel interval slider (`3s–30s`).
   - Transition FX selector (`Instant Cut`, `Smooth Slide`, `Cross Fade`).
   - Screen rotation mask checkboxes (`Clock`, `Weather`, `Crypto`, `YouTube`, `Battery`, `Ambient SHT30`).
3. **Time, Date & NTP Sync**:
   - POSIX timezone string input with quick chips (`CET/CEST`, `UTC`, `EST`, `PST`).
   - 24-Hour time format toggle.
   - NTP time server hostname (`pool.ntp.org`).
4. **Online Data Feeds & API Keys**:
   - Weather city name and OpenWeatherMap API key.
   - Crypto symbol (`BTC`, `ETH`, `SOL`, `BNB`, `DOGE`, etc.) and currency (`USD`, `EUR`).
   - YouTube channel ID.
5. **Multi-Network Wi-Fi Memory**:
   - Inspect and configure slots 0 through 3.
   - Set SSID and Password for any slot.
   - One-tap switch to connect clock to any saved slot.
6. **Commit to Hardware Flash**:
   - Tap `💾 Save All Settings to Clock EEPROM & Flash` to permanently store configurations.
