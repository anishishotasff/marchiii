# 🔥 MARICHA - ESP32 BLE Rubber Ducky Web Flasher

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/anishishotasff/marchiii)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Platform](https://img.shields.io/badge/Platform-ESP32--C5%20%7C%20S3%20%7C%20WROOM--32U-orange.svg)](https://www.espressif.com)
[![Web Serial](https://img.shields.io/badge/Web%20Serial%20API-Supported-brightgreen.svg)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Serial_API)

**MARICHA** is a browser-based ESP32 firmware flasher and BLE attack framework. Flash ESP32 directly from your browser (desktop or Android phone), then control BLE spoofing attacks to trigger device pairing popups on iPhone, Android, and Windows.

> 🎯 **Perfect for:** Security researchers, penetration testers, red teamers using Kali NetHunter on Android phones.

---

## 🌟 Features

### 📱 Phone Popup Attacks
- **iPhone/iOS:** Trigger AirTag, AirPods, Apple TV popups
- **Android:** Trigger pairing popups for keyboards, mice, gamepads, Android TV
- **Windows:** Microsoft Swift Pair popup notifications
- Real-time BLE profile switching via web dashboard

### ⚡ Browser-Based Flashing
- **No installation required** - works 100% in your browser
- Flash ESP32 from **Windows, Mac, Linux, or Android** (Chrome/Edge/Brave)
- Supports **Kali NetHunter** phones with USB-OTG
- Automatic chip detection (ESP32-C5, S3, WROOM-32U)
- Built-in firmware for UART and USB variants

### 🎛️ Web Control Dashboard
- Connect to ESP32's Wi-Fi (`Maricha-XXXX`)
- Access dashboard at `http://192.168.4.1`
- Switch BLE profiles in real-time
- Run HID keystroke injection payloads
- Monitor connection status and logs

### 🔧 HID Attack Capabilities
- Keystroke injection (Rubber Ducky style)
- DuckyScript payload support
- Custom PowerShell/Bash command execution
- Multi-line script editor
- Emergency abort function

---

## 📋 Table of Contents

- [Quick Start](#-quick-start)
- [Supported Hardware](#-supported-hardware)
- [Installation Methods](#-installation-methods)
  - [Method 1: Web Flasher (Easiest)](#method-1-web-flasher-easiest)
  - [Method 2: Kali NetHunter / Linux](#method-2-kali-nethunter--linux)
  - [Method 3: Windows PowerShell](#method-3-windows-powershell)
- [Deploy to Vercel](#-deploy-to-vercel)
- [Usage Guide](#-usage-guide)
  - [Phone Popup Attacks](#phone-popup-attacks)
  - [HID Payloads](#hid-payloads)
  - [Serial Commands](#serial-commands)
- [Project Structure](#-project-structure)
- [Legal Disclaimer](#-legal-disclaimer)
- [Troubleshooting](#-troubleshooting)
- [Contributing](#-contributing)

---

## 🚀 Quick Start

### From Any Device (Browser Method)

1. **Open the web flasher:**
   - Live demo: `https://marchiii.vercel.app` *(or deploy your own)*
   - Or open `web-flasher.html` locally in Chrome/Edge/Brave

2. **Flash your ESP32:**
   - Connect ESP32 via USB
   - Click **⚡ Connect & Flash MARICHA**
   - Select your board type (ESP32-C5 / S3 / WROOM-32U)
   - Confirm and flash (takes ~60 seconds)

3. **Connect to ESP32:**
   - ESP32 reboots and broadcasts Wi-Fi: `Maricha-XXXX`
   - Password: `12345678`
   - Open browser: `http://192.168.4.1`

4. **Launch attacks:**
   - Go to **📱 Phone Popup** tab
   - Select a profile (AirTag, Keyboard, etc.)
   - Click **▶ Start Advertising**
   - Target devices will show pairing popups!

---

## 💻 Supported Hardware

| Board / Chip | Architecture | Features | Console Types |
|--------------|--------------|----------|---------------|
| **ESP32-C5** | RISC-V 32-bit | Dual-band Wi-Fi (2.4/5GHz) + BLE 5.0 | UART, USB |
| **ESP32-S3** | Xtensa LX7 Dual-Core | 2.4GHz Wi-Fi + BLE 5.0 | UART, USB |
| **ESP32-WROOM-32U** | Xtensa LX6 Dual-Core | 2.4GHz Wi-Fi + BLE 4.2 (External Antenna) | UART only |

> ⚠️ **Important:** ESP32-WROOM-32U requires an external antenna connected to the U.FL connector for Wi-Fi to work.

---

## 📦 Installation Methods

### Method 1: Web Flasher (Easiest)

**Requirements:**
- Chrome, Edge, Brave, or Opera browser (desktop or Android)
- USB cable (data cable, not charge-only)

**Steps:**

1. **Open the flasher:**
   ```
   https://marchiii.vercel.app/web-flasher.html
   ```
   Or open `web-flasher.html` locally (works offline!)

2. **Connect ESP32:**
   - Plug ESP32 into USB port
   - Click **⚡ Connect & Flash MARICHA**
   - Browser will show available serial ports

3. **Select your board:**
   - Choose chip: ESP32-C5 / S3 / WROOM-32U
   - Choose console: UART (standard) or USB (native USB boards)
   - Choose baud rate: 460800 (recommended)

4. **Flash firmware:**
   - Click **Confirm & Flash Now**
   - Wait 60 seconds
   - Done! ESP32 will reboot automatically

---

### Method 2: Kali NetHunter / Linux

**On Android Phone (NetHunter):**

#### Step 1: Install esptool
```bash
# Open Termux on NetHunter
pkg install python
pip install esptool
```

#### Step 2: Find ESP32 port
```bash
# Connect ESP32 via USB-OTG cable
ls /dev/ttyUSB*
# Output: /dev/ttyUSB0 (or /dev/ttyACM0)
```

#### Step 3: Flash firmware

**For ESP32-C5 (UART):**
```bash
python -m esptool --chip esp32c5 -p /dev/ttyUSB0 -b 460800 \
  --before default_reset --after hard_reset --no-stub write_flash \
  --flash_mode dio --flash_size 4MB --flash_freq 80m \
  0x2000 firmware/esp32-c5/uart/bootloader.bin \
  0x8000 firmware/esp32-c5/uart/partition-table.bin \
  0x10000 firmware/esp32-c5/uart/app.bin
```

**For ESP32-S3 (UART):**
```bash
python -m esptool --chip esp32s3 -p /dev/ttyUSB0 -b 460800 \
  --before default_reset --after hard_reset write_flash \
  --flash_mode dio --flash_size 4MB --flash_freq 80m \
  0x0 firmware/esp32-s3/uart/bootloader.bin \
  0x8000 firmware/esp32-s3/uart/partition-table.bin \
  0x10000 firmware/esp32-s3/uart/app.bin
```

**For ESP32-WROOM-32U:**
```bash
python -m esptool --chip esp32 -p /dev/ttyUSB0 -b 460800 \
  --before default_reset --after hard_reset write_flash \
  --flash_mode dio --flash_size 4MB --flash_freq 40m \
  0x1000 firmware/esp32-wroom-32u/uart/bootloader.bin \
  0x8000 firmware/esp32-wroom-32u/uart/partition-table.bin \
  0x10000 firmware/esp32-wroom-32u/uart/app.bin
```

#### Step 4: Access from phone
```bash
# ESP32 reboots and starts Wi-Fi
# On your phone:
1. Connect to Wi-Fi: "Maricha-XXXX" (password: 12345678)
2. Open Chrome browser
3. Go to: http://192.168.4.1
4. Control everything from your phone!
```

---

### Method 3: Windows PowerShell

#### Step 1: Install esptool
```powershell
pip install --upgrade esptool
```

#### Step 2: Check COM port
```powershell
Get-CimInstance Win32_PnPEntity | Where-Object { $_.Caption -match 'COM\d+' } | Select-Object Caption
# Output: Silicon Labs CP210x USB to UART Bridge (COM5)
```

#### Step 3: Use PowerShell script
```powershell
# ESP32-C5 UART:
.\flash-windows.ps1 -Port COM5 -Chip esp32-c5 -Console uart

# ESP32-S3 USB:
.\flash-windows.ps1 -Port COM5 -Chip esp32-s3 -Console usb

# ESP32-WROOM-32U:
.\flash-windows.ps1 -Port COM5 -Chip esp32-wroom-32u -Console uart
```

---

## ☁️ Deploy to Vercel

Host your own web flasher on Vercel (free HTTPS hosting):

### Option 1: One-Click Deploy

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/anishishotasff/marchiii)

### Option 2: Manual Deploy

```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
cd marchiii
vercel --prod

# Output: https://your-project.vercel.app
```

### Option 3: GitHub Integration

1. Go to https://vercel.com/new
2. Import Git Repository: `anishishotasff/marchiii`
3. Click **Deploy**
4. Every `git push` auto-deploys!

**Access from NetHunter:**
```
https://marchiii.vercel.app
```
Now you can flash ESP32 from your phone's browser anywhere!

---

## 📖 Usage Guide

### Phone Popup Attacks

#### iPhone / iOS Popups

**AirTag Popup:**
```bash
# On dashboard (http://192.168.4.1):
1. Go to 📱 Phone Popup tab
2. Click "AirTag" card
3. Click "▶ Start Advertising"
4. Hold ESP32 near iPhone
5. iPhone shows: "AirTag Detected" full-screen popup
```

**Other iOS Profiles:**
- **Apple TV** - Media device popup
- **AirPods** - AirPods pairing animation
- **JioTag** - Tracker beacon popup

#### Android Popups

**Keyboard/Mouse Popup:**
```bash
1. Click "Wireless Keyboard" or "Wireless Mouse"
2. Click "▶ Start Advertising"
3. Android shows: "New Bluetooth device" bottom sheet
```

**Custom Name for Better Results:**
```bash
# Use familiar brand names:
"Galaxy Buds"
"Pixel Buds"
"Sony WH-1000XM5"
# Android recognizes these and shows popup faster
```

#### Windows Popups

**Microsoft Swift Pair:**
```bash
1. Click "🪟 Swift Pair (Windows)"
2. Click "▶ Start Advertising"
3. Windows 10/11 shows: "Connect device?" notification
```

---

### HID Payloads

Once a device pairs and connects, you can inject keystrokes:

#### Quick Test Payload
```bash
# On dashboard, Payloads tab:
1. Select "Notepad + Hello"
2. Click "Run"
# Opens Notepad on target PC and types greeting
```

#### Custom PowerShell Payload
```bash
# On dashboard:
1. Select "Custom PowerShell"
2. Enter command:
   Get-Process | Out-File C:\processes.txt
3. Click "Run"
# ESP32 opens PowerShell and runs your command
```

#### DuckyScript Payload
```bash
# Multi-line script:
GUI r
DELAY 500
STRING powershell
ENTER
DELAY 1000
STRING Write-Host "Hello from MARICHA"
ENTER
```

**Supported Commands:**
- `STRING <text>` - Type text
- `DELAY <ms>` - Wait milliseconds
- `ENTER`, `TAB`, `ESC`, `BACKSPACE`
- `GUI r` - Windows key + R
- `CTRL SHIFT ESC` - Task Manager
- `ALT F4` - Close window
- `REM <comment>` - Comment line

---

### Serial Commands

Access via **📟 Serial Monitor** tab or USB serial (115200 baud):

#### BLE Profile Commands
```bash
profiles                 # List all profiles
profile airtag           # Set AirTag profile
profile appletv          # Set Apple TV profile
profile keyboard         # Set keyboard profile
profile mouse            # Set mouse profile
profile gamepad          # Set gamepad profile
name Galaxy Buds         # Set custom BLE name (25 char max)
appearance 0x0180        # Set raw appearance hex code
```

#### Advertising Control
```bash
1 / start                # Start BLE advertising
0 / stop                 # Stop advertising
mode swift               # Microsoft Swift Pair mode
mode beacon              # Standard BLE beacon mode
duration 30              # Set advertising timeout (5-60 sec)
2 / status               # Show connection status
```

#### HID Commands
```bash
4 / hid                  # Show HID menu
5 / hello                # Run test payload
payload begin            # Enter multi-line script mode
  <type your script>
END                      # Finish script entry
payload run              # Execute loaded script
abort                    # Emergency stop - release all keys
```

#### System Commands
```bash
menu / help              # Show all commands
wifi                     # Show current SSID/password
wifi set MyNet Pass123   # Change Wi-Fi credentials
forget                   # Clear Bluetooth pairing bonds
```

---

## 📁 Project Structure

```
marchiii/
├── web-flasher.html              # Main browser flasher interface
├── index.html                    # Redirect page
├── esptool-bundle.js             # Offline esptool library (works without internet)
├── vercel.json                   # Vercel deployment config
├── package.json                  # Project metadata
├── flash-windows.ps1             # Windows PowerShell flash script
│
├── firmware/
│   ├── esp32-c5-uart.js          # ESP32-C5 UART firmware (base64 embedded)
│   ├── esp32-c5-usb.js           # ESP32-C5 USB firmware
│   ├── esp32-s3-uart.js          # ESP32-S3 UART firmware
│   ├── esp32-s3-usb.js           # ESP32-S3 USB firmware
│   ├── esp32-wroom-32u-uart.js   # ESP32 WROOM-32U firmware
│   │
│   ├── esp32-c5/
│   │   ├── uart/
│   │   │   ├── bootloader.bin
│   │   │   ├── partition-table.bin
│   │   │   └── app.bin
│   │   └── usb/
│   │       ├── bootloader.bin
│   │       ├── partition-table.bin
│   │       └── app.bin
│   │
│   ├── esp32-s3/
│   │   ├── uart/
│   │   │   ├── bootloader.bin
│   │   │   ├── partition-table.bin
│   │   │   └── app.bin
│   │   └── usb/
│   │       ├── bootloader.bin
│   │       ├── partition-table.bin
│   │       └── app.bin
│   │
│   └── esp32-wroom-32u/
│       └── uart/
│           ├── bootloader.bin
│           ├── partition-table.bin
│           └── app.bin
│
├── QUICK-START.md                # Quick reference guide
├── VERCEL-DEPLOY.md              # Vercel deployment guide
├── DEPLOY-NOW.md                 # Step-by-step deploy instructions
└── README.md                     # This file
```

---

## ⚠️ Legal Disclaimer

**THIS SOFTWARE IS INTENDED FOR EDUCATIONAL, RESEARCH, AND AUTHORIZED SECURITY TESTING PURPOSES ONLY.**

### Legal Use Only
- ✅ Security research in controlled lab environments
- ✅ Authorized penetration testing with written permission
- ✅ Educational demonstrations on your own devices
- ✅ Responsible vulnerability disclosure

### Illegal Activities
- ❌ Unauthorized access to devices you don't own
- ❌ Testing on public infrastructure without permission
- ❌ Malicious attacks or harassment
- ❌ Any violation of local, state, or federal laws

### Responsibility
By using MARICHA, you agree:
1. You will only use this tool on devices you own or have explicit written authorization to test
2. You understand that unauthorized access to computer systems is illegal in most jurisdictions
3. You accept full responsibility for your actions
4. The authors and contributors are not liable for any misuse, damage, or legal consequences

### Ethical Security Research
- Always obtain written permission before testing
- Document and disclose vulnerabilities responsibly
- Respect privacy and data protection laws
- Follow coordinated disclosure practices

---

## 🛠️ Troubleshooting

### Web Flasher Issues

**"Web Serial not supported"**
- Use Chrome, Edge, Brave, or Opera (desktop or Android)
- Firefox and Safari don't support Web Serial API yet
- Ensure site is HTTPS (Vercel provides this automatically)

**"Device not detected"**
- Check USB cable is a data cable (not charge-only)
- Try different USB port
- Hold BOOT button, press RESET, release BOOT, try again
- Check Device Manager (Windows) or `ls /dev/ttyUSB*` (Linux)

**"Upload failed / timeout"**
- Lower baud rate to 115200
- Check USB cable quality
- Some boards need BOOT button held during flash

### NetHunter Issues

**"Permission denied: /dev/ttyUSB0"**
```bash
sudo chmod 666 /dev/ttyUSB0
# Or permanently:
sudo usermod -aG dialout $USER
# Then reboot
```

**"ESP32 not showing in /dev/"**
```bash
# Check if kernel sees device:
dmesg | tail -20
# Should show: "USB Serial device attached"

# Install USB drivers if needed:
pkg install libusb
```

### Wi-Fi Issues

**"Can't connect to Maricha-XXXX"**
- ESP32-WROOM-32U **requires external antenna** on U.FL port
- Try moving closer (< 5 meters)
- Check password is exactly: `12345678`
- Reboot ESP32 (unplug/replug USB)

**"Connected but can't open 192.168.4.1"**
- Disable mobile data temporarily
- Try `http://192.168.4.1/` (with trailing slash)
- Disable "Auto-connect to best Wi-Fi"
- Clear browser cache

### BLE Issues

**"No popup appears on target device"**
- Ensure target device has Bluetooth ON
- Move ESP32 closer (< 3 meters for best results)
- Some profiles work better on certain OS versions
- Try different BLE profiles
- Check status with command: `2`

**"Paired but HID not working"**
- Run status command: `2` (should show "HID READY")
- Try emergency abort: `abort`
- Restart advertising: `0` then `1`
- Re-pair from target device settings

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

### Report Issues
- Open an issue on GitHub with:
  - Your ESP32 board model
  - Operating system (Windows/Linux/Android)
  - Browser version (if using web flasher)
  - Full error message or screenshot

### Submit Pull Requests
- Fork the repository
- Create a feature branch: `git checkout -b feature-name`
- Make your changes
- Test on actual hardware
- Submit PR with clear description

### Add New Features
Ideas for contributions:
- Additional BLE device profiles
- More DuckyScript commands
- Custom payload templates
- UI/UX improvements
- Better error handling
- Support for more ESP32 variants

### Documentation
- Fix typos or unclear instructions
- Add translations
- Create video tutorials
- Write blog posts about your security research

---

## 📄 License

MIT License - see [LICENSE](LICENSE) file for details

Copyright (c) 2024 TechChip

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED.

---

## 🔗 Links

- **Live Demo:** https://marchiii.vercel.app
- **GitHub Repository:** https://github.com/anishishotasff/marchiii
- **Issue Tracker:** https://github.com/anishishotasff/marchiii/issues
- **Espressif Documentation:** https://docs.espressif.com/projects/esp-idf/en/latest/esp32/
- **Web Serial API:** https://developer.mozilla.org/en-US/docs/Web/API/Web_Serial_API

---

## 🙏 Acknowledgments

- **Espressif Systems** - ESP32 platform
- **esptool-js** - Browser-based ESP32 flashing
- **TechChip** - Original MARICHA firmware development
- **Kali NetHunter** - Mobile penetration testing platform
- Security research community for responsible disclosure practices

---

## 📊 Statistics

- **Supported Chips:** 3 (ESP32-C5, S3, WROOM-32U)
- **BLE Profiles:** 15+ (AirTag, AirPods, Android TV, Keyboard, Mouse, etc.)
- **Platforms:** Windows, macOS, Linux, Android (Kali NetHunter)
- **Target OS:** iOS, Android, Windows 10/11
- **Deployment:** Vercel (free HTTPS hosting)
- **License:** MIT (Open Source)

---

## 🎯 Use Cases

### Security Research
- BLE protocol analysis
- Swift Pair vulnerability testing
- HID injection proof-of-concepts
- Bluetooth pairing mechanism research

### Penetration Testing
- Social engineering attack demonstrations
- Physical security assessments
- Red team engagements
- Client security awareness training

### Education
- Learning BLE protocols
- Understanding Bluetooth security
- Hardware hacking workshops
- Cybersecurity course demonstrations

---

<div align="center">

**Made with ❤️ for the security research community**

⭐ Star this repo if you find it useful!

🐛 Report bugs | 💡 Request features | 🤝 Contribute

</div>

---

**Last Updated:** December 2024
**Version:** 1.2.0
**Maintainer:** TechChip
