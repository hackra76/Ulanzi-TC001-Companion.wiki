# Troubleshooting & FAQ 🛠️❓

### 1. The clock is not discovered automatically
- **Same Wi-Fi Network**: Make sure your phone and the Ulanzi TC001 clock are connected to the same Wi-Fi SSID and local subnet. Client isolation (often enabled on guest Wi-Fi) blocks mDNS packets.
- **mDNS Multicast**: Some dual-band routers (2.4 GHz vs 5 GHz) block multicast forwarding between bands. If mDNS resolution (`ulanzi-tc001.local`) fails, use the **Scan Subnet** button or enter the clock's IP address manually into the `IP or Hostname` field and tap **Connect**.

### 2. Notifications are not forwarding to the clock
- **Notification Access Permission**: Android requires explicit system permission for background notification listening. Go to Tab 4 (`Push Alerts`) and tap **Grant Access** if the banner appears, then toggle **Ulanzi TC001 Companion** ON in Android system settings.
- **Battery Optimization / Doze Mode**: If Android terminates background forwarding after some time, go to your phone's `App Info -> Battery -> Unrestricted` to prevent background freezing.
- **Ongoing Notifications**: Persistent ongoing notifications (such as foreground media players and download progress bars) are suppressed by default to prevent spamming the clock.

### 3. Media playback is not streaming to clock
- **Active Playback**: Ensure music is actively playing in Spotify, YouTube Music, Apple Music, or a compatible media app.
- **Service Toggle**: Verify that the switch in Tab 3 (`Media Sync`) is turned **ON**.
- **Spotify Broadcast Status**: In Spotify Settings, ensure **Device Broadcast Status** is enabled if applicable.

### 4. Settings not persisting on the clock after reboot
- Make sure to scroll to Section 6 of Tab 5 (`Hardware Setup`) and tap **💾 Save All Settings to Clock EEPROM & Flash**. Settings submitted via the web portal or companion app must be written to ESP32 flash memory to survive a power cycle.
