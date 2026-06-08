# Evil Twin Attack with ESP32 - WiFi Security Lab

A wireless security lab implementation where an ESP32 creates a rogue access point, clones a legitimate WiFi SSID, and serves a professional captive portal to capture credentials. Built purely for educational purposes to understand how evil twin attacks work at the protocol level and how to defend against them.

## Disclaimer

**This project is for educational purposes only. All testing must be performed in an isolated lab environment on devices you own or have explicit permission to test. Unauthorized use of these techniques against networks you do not own is illegal in most jurisdictions. The author assumes no liability for misuse of this code.**

## Research Question

*Can an ESP32 - a microcontroller costing less than $5 - successfully impersonate a legitimate WiFi AP, redirect victim traffic through a captive portal, and capture credentials without the victim noticing?*

## Features

- Rogue Access Point with customizable SSID (open network / no password required)
- DNS Spoofing - redirects all HTTP requests to captive portal
- Professional captive portal UI resembling legitimate ISP authentication page
- Credential harvesting (username + password)
- Serial output for monitoring captured credentials
- Compatible with ESP32 DevKit V1 and similar boards

## Demo

### Login Page (Captive Portal)

<img src="pict/loginpage.jpeg" alt="Login Page" width="350">

*Figure 1: Professional captive portal page shown to victims after connecting to the rogue AP*

### Credentials Captured

![Credentials Capture](pict/credential_capture.jpg)

*Figure 2: Captured credentials displayed in Arduino IDE Serial Monitor*

## Attack Flow

```
Victim                     ESP32                   
   |                         |
   | 1. Clicks WiFi          |
   | "FreeWifi"        |
   | ----------------------> |
   |                         |
   | 2. Connects instantly   |
   |    (no password prompt) |
   | <---------------------- |
   |                         |
   | 3. Opens browser        |
   | ----------------------> |
   |                         |
   | 4. DNS spoofing         |
   |    redirects to         |
   |    captive portal       |
   | <---------------------- |
   |                         |
   | 5. Victim enters        |
   |    username & password  |
   | ----------------------> |
   |                         |
   | 6. Credentials          |
   |    captured & displayed |
   |    in Serial Monitor    |
   |                         |
```

## Hardware Requirements

| Component | Specification |
|-----------|---------------|
| Microcontroller | ESP32 DevKit V1 (or any ESP32 board) |
| USB Cable | Data cable (not charging-only) |
| Power Source | USB port or power bank |

## Software Requirements

- Arduino IDE (version 1.8.x or 2.x)
- ESP32 board package for Arduino IDE

## Installation

### 1. Install ESP32 Board Package in Arduino IDE

1. Open Arduino IDE
2. Go to **File > Preferences**
3. Add this URL to **Additional Boards Manager URLs**:
   ```
   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
   ```
4. Go to **Tools > Board > Boards Manager**
5. Search for **ESP32**
6. Install **esp32 by Espressif Systems**

### 2. Select the Correct Board

Go to **Tools > Board > ESP32 Arduino** and select:
```
ESP32 Dev Module
```

### 3. Select the Correct Port

Go to **Tools > Port** and select the port where your ESP32 is connected (e.g., COM3 on Windows, /dev/ttyUSB0 on Linux)

### 4. Upload the Code

1. Open the `evil_twin_attack.ino` file
2. Modify the SSID configuration (line 10-12) to match your target
3. Click the **Upload** button (right arrow icon)

### Manual Boot Mode (If Upload Fails)

If you see "Connecting..." stuck, manually enter boot mode:

1. Press and **HOLD** the **BOOT** button on ESP32
2. Press and **RELEASE** the **EN** (reset) button
3. **RELEASE** the **BOOT** button
4. Click **Upload** again

## Configuration

Open the code and modify these lines:

```cpp
// ========== CONFIGURATION ==========
const char* evil_ssid = "FreeWifi";        // Target WiFi SSID
const int wifi_channel = 6;                      // WiFi channel (1-13)
const int ssid_hidden = 0;                       // 0 = visible, 1 = hidden
```

- **evil_ssid**: Change to the SSID you want to clone
- **wifi_channel**: Match the channel of the target AP for better results
- **ssid_hidden**: Set to 0 for visible AP, 1 for hidden SSID

## How to Use

### After Uploading the Code

1. Open **Serial Monitor** (magnifying glass icon in top right corner)
2. Set baud rate to **115200** (bottom right corner of Serial Monitor)
3. Press the **EN** button on ESP32 to reset

Expected output in Serial Monitor:

```
==========================================
   EVIL TWIN AP - Credential Capture
==========================================
SSID: FreeWifi
Mode: OPEN NETWORK (tanpa password)
Channel: 6
AP IP Address: 192.168.4.1

EVIL TWIN AP BERJALAN
Mode: OPEN NETWORK (tanpa password)
Capturing: USERNAME + PASSWORD
==========================================
```

### From Victim Device (Test Phone/Laptop)

1. Scan for WiFi networks
2. Find and click the SSID you configured (e.g., "FreeWifi")
3. Connect - no password required (open network)
4. Open any browser
5. A professional login page will appear asking for username and password
6. Enter any test credentials (e.g., "testuser" / "testpass123")
7. Click "Login & Lanjutkan"

### Check Captured Credentials

Look at the Serial Monitor - you will see:

```
==========================================
CREDENTIALS CAPTURED
==========================================
USERNAME : testuser
PASSWORD : testpass123
==========================================
```

*Refer to Figure 2 above for a screenshot example.*

## Project Phases

| Phase | Description | Status |
|-------|-------------|--------|
| Phase 1 | Fake AP with DHCP (open network) | Complete |
| Phase 2 | Captive Portal + DNS Spoofing | Complete |
| Phase 3 | Credential Capture (username + password) | Complete |
| Phase 4 | Deauth Integration (force victim off legitimate AP) | Planned |
| Phase 5 | Detection & Defense Documentation | Planned |

## Limitations

| Limitation | Explanation |
|------------|-------------|
| No internet passthrough | Victims cannot access the internet after login |
| No credential verification | Cannot verify if captured credentials are correct |
| HTTP only | No HTTPS support for the captive portal |
| No persistent storage | Credentials are only displayed, not saved to flash |

## Detection & Mitigation

How to detect an evil twin attack:

| Detection Method | Difficulty |
|------------------|------------|
| Check BSSID (MAC address) against legitimate AP | Medium |
| Look for duplicate SSIDs in WiFi scan | Easy |
| Certificate warning on HTTPS sites | Easy (but often ignored) |
| Unexpected captive portal prompts | Easy |

How to protect yourself:

| Mitigation | Effectiveness |
|------------|---------------|
| Use WPA3 | High |
| Use VPN on public WiFi | Very High |
| Verify SSL certificates | High |
| Disable auto-connect to open networks | High |
| Use 4G/5G for sensitive transactions | Very High |

## Technical Details

### Libraries Used

| Library | Purpose |
|---------|---------|
| WiFi.h | ESP32 WiFi control (SoftAP mode) |
| DNSServer.h | DNS spoofing implementation |
| WebServer.h | HTTP server for captive portal |

### Memory Usage

| Component | Size |
|-----------|------|
| Program storage | ~890 KB (67% of ESP32 capacity) |
| Dynamic memory (RAM) | ~45 KB (13% of ESP32 capacity) |

### ESP32 Pinout

No external connections required. The ESP32 runs standalone using its internal WiFi antenna.

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Board not detected | Check USB cable (must be data cable). Try different USB port. |
| Upload stuck at "Connecting..." | Manual boot mode: Hold BOOT, press EN, release BOOT |
| No output in Serial Monitor | Check baud rate = 115200. Press EN button to reset. |
| Captive portal not appearing | Check DNS spoofing. Manually open http://192.168.4.1 |
| Login page loads but credentials not captured | Check form action="/login" and POST method |

## Future Improvements

- [ ] Add deauthentication attack module
- [ ] Store captured credentials in SPIFFS
- [ ] Add internet passthrough via second WiFi interface
- [ ] Clone specific website login pages (Facebook, Google, etc.)
- [ ] Add OLED display support for real-time monitoring
- [ ] Add button controls for standalone operation

## Repository Structure

```
evil-twin-esp32/
├── evil_twin_attack.ino      # Main Arduino sketch
├── README.md                  # This file
├── pict/               # Demo screenshots
│   ├── loginpage.jpeg         # Captive portal page
│   └── credential_capture.jpg # Serial Monitor output
└── LICENSE                    # MIT License
```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Author

"There's no failure, when the goal is to learn"
Miftahul Khoiriyah - Informatics Student

## Acknowledgments

- Espressif for ESP32 platform
- Arduino community for libraries and documentation
- Security researchers who share knowledge about wireless security

---

