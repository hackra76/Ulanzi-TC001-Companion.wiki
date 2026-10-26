# Welcome to the Ulanzi TC001 Companion Wiki 📱✨

The **Ulanzi TC001 Companion App** is the official modern Android application designed for the **[Ulanzi TC001 Smart Pixel Desktop Clock](https://github.com/hackra76/Ulanzi-TC001-Evolved)** running the **Ulanzi TC001 Evolved** firmware.

Built using **Kotlin**, **Jetpack Compose**, and **Material 3**, this app is engineered as a complete, standalone replacement for the ESP32 web portal while adding exclusive mobile features such as real-time Spotify broadcasting and background notification forwarding.

---

## 🧭 Wiki Table of Contents

- **[User Guide](User-Guide)**: Complete walkthrough of all 5 functional hubs (Live Matrix, Hardware Controls, Media Broadcaster, Notification Forwarding, and Hardware Setup).
- **[Web Portal Parity](Web-Portal-Parity)**: Detailed mapping comparing the Android app capabilities against the clock's built-in web portal.
- **[Architecture & Tech Stack](Architecture-and-Tech-Stack)**: In-depth technical architecture covering Jetpack Compose, Coroutines, StateFlow, DataStore, and OkHttp.
- **[Troubleshooting Guide](Troubleshooting)**: Common connection issues, mDNS network discovery tips, Android permission setups, and battery optimization guidance.

---

## ⚡ Quick Start

1. **Install the APK**: Download the latest release APK from [GitHub Releases](https://github.com/hackra76/Ulanzi-TC001-Companion/releases) and install it on your Android 8.0+ device.
2. **Connect to Wi-Fi**: Ensure your Android phone and your Ulanzi TC001 clock are connected to the same Wi-Fi network or local subnet.
3. **Launch the App**: The app will automatically probe the network using mDNS (`ulanzi-tc001.local`) and subnet discovery. Tap **Select** when your device appears.
4. **Grant Permissions**: For notification forwarding, tap the prompt to grant Android Notification Listener access.
