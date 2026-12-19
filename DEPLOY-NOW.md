# 🚀 Deploy MARICHA to Vercel RIGHT NOW (No Installation Required!)

## Method 1: Drag & Drop (EASIEST - 2 Minutes)

### Step 1: Prepare Files
Your files are ready! The folder `e:\maricha-main\maricha-main\` contains everything needed.

### Step 2: Go to Vercel
1. Open your browser and go to: **https://vercel.com**
2. Click **"Sign Up"** (use GitHub, Google, or email)
3. After login, click **"Add New Project"**

### Step 3: Upload Your Project
1. Click **"Browse"** or **drag the entire `maricha-main` folder** into the upload area
2. Vercel will upload all files (HTML, JS, firmware)
3. Project name will auto-fill as `maricha-main` (you can change it to `maricha-flasher`)

### Step 4: Deploy
1. Keep all settings as default (Vercel reads `vercel.json` automatically)
2. Click **"Deploy"**
3. Wait 30-60 seconds

### Step 5: Get Your Live URL
Vercel will show: 
```
✅ Deployment Complete!
🌐 https://maricha-flasher.vercel.app
```

**DONE!** Copy that URL and open it on your NetHunter phone.

---

## Method 2: GitHub + Vercel (Automatic Updates)

If you want automatic deployments whenever you update files:

### Step 1: Create GitHub Repository
```bash
cd e:\maricha-main\maricha-main
git init
git add .
git commit -m "Initial MARICHA web flasher"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/maricha-flasher.git
git push -u origin main
```

### Step 2: Connect to Vercel
1. Go to https://vercel.com/new
2. Click **"Import Git Repository"**
3. Select your GitHub repo: `YOUR_USERNAME/maricha-flasher`
4. Click **"Deploy"**

Now every time you `git push`, Vercel automatically updates the live site!

---

## 📱 Use from Kali NetHunter Phone

Once deployed, on your NetHunter phone:

### Step 1: Flash ESP32
1. Open **Chrome browser** on NetHunter
2. Go to your Vercel URL: `https://maricha-flasher.vercel.app`
3. Plug ESP32 into phone via USB-OTG cable
4. Click **⚡ Connect & Flash MARICHA**
5. Grant USB permissions
6. Select device (usually `/dev/ttyUSB0`)
7. Click **"Confirm & Flash Now"**

### Step 2: Control from Phone Dashboard
1. ESP32 will reboot and start Wi-Fi: `Maricha-XXXX` (password: `12345678`)
2. Connect your NetHunter phone to that Wi-Fi
3. Open browser: `http://192.168.4.1`
4. You now have full control:
   - **Connect** tab: Start BLE advertising
   - **Payloads** tab: Run HID attacks
   - **Settings** tab: Change Wi-Fi credentials

### Step 3: Phone Popup Attacks
On the web dashboard (`192.168.4.1`):
1. Go to **Payloads** or use serial commands
2. Set BLE profile: `profile airtag` (for iPhone) or `profile keyboard` (for Android)
3. Type `1` or click **Start** to begin advertising
4. Target phones nearby will show pairing popups!

---

## 🎯 All Commands You Can Run

Once connected to `http://192.168.4.1`, use the web interface or serial commands:

### BLE Profile Commands
```
profiles          # List all available BLE profiles
profile airtag    # iPhone AirTag popup
profile appletv   # Apple TV popup
profile keyboard  # Keyboard pairing popup (Android/Windows)
profile mouse     # Mouse pairing popup
profile gamepad   # Game controller popup
name Galaxy Buds  # Set custom BLE name (25 char max)
```

### Advertising Control
```
1 / start         # Start BLE advertising
0 / stop          # Stop advertising
mode swift        # Microsoft Swift Pair (Windows popup)
mode beacon       # Standard BLE beacon
duration 30       # Set advertising timeout (5-60 seconds)
```

### HID Payload Commands
```
4 / hid           # Show HID menu
5 / hello         # Test: Open Notepad + type greeting
payload begin     # Enter multi-line script mode (type END to finish)
payload run       # Execute loaded script
abort             # Emergency stop
```

### System Commands
```
menu / help       # Show all commands
2 / status        # Show connection & HID status
wifi              # Show current Wi-Fi SSID/password
wifi set MyNet P@ss123  # Change Wi-Fi credentials
forget            # Clear Bluetooth pairing bonds
```

---

## 🔥 Example Attack Flow (NetHunter → Target iPhone)

```bash
# On NetHunter, after connecting to ESP32's Wi-Fi (192.168.4.1):

1. Open browser: http://192.168.4.1
2. Console → type: profile airtag
3. Console → type: 1
4. Hold ESP32 near target iPhone
5. iPhone shows: "AirTag Detected" full-screen popup
6. When target clicks "Connect", device is paired
7. Console → type: 5 (runs "Hello" payload as test)
8. Payload types into their device!
```

---

## 📊 Monitor All Activity

The web dashboard shows:
- **BLE Status:** Advertising, Connected, Paired
- **Device Info:** MAC address, connection state
- **Payload Status:** Running, Completed, Aborted
- **Live Serial Log:** All ESP32 output in real-time

Everything you need to see is on your NetHunter screen at `http://192.168.4.1`.

---

## 🛡️ Security Research Use Only

**Legal Disclaimer:**
- This tool is for **educational and authorized security testing only**
- Testing on devices you don't own is **illegal**
- Use only in isolated lab environments or on your own devices
- The author is not responsible for misuse

---

## 🆘 Troubleshooting

**Vercel: "Build failed"**
- Just use drag-and-drop method (Method 1)
- No build step needed — it's static HTML

**NetHunter: "Web Serial not supported"**
- Use Chrome or Brave browser (not Firefox)
- Ensure site is HTTPS (Vercel provides this automatically)

**ESP32: "Device not detected"**
- Check USB-OTG cable works (`ls /dev/ttyUSB*` in Termux)
- Try different USB port/cable
- Hold BOOT button while connecting

**Wi-Fi: "Can't connect to Maricha-XXXX"**
- ESP32-WROOM-32U needs external antenna on U.FL connector
- Try moving closer to ESP32
- Check password is `12345678`

---

## 🎉 You're All Set!

**Live URL:** `https://your-project.vercel.app`

Access it from anywhere:
- ✅ NetHunter phone browser (Chrome)
- ✅ Desktop browser (flash ESP32 from PC)
- ✅ Tablet, laptop, any device with USB or network access to ESP32

**TechChip · MARICHA v1.2.0**
