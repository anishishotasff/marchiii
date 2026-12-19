# Deploy MARICHA Web Flasher to Vercel

This guide shows how to deploy the MARICHA web flasher to Vercel so you can access it from your Kali NetHunter phone.

---

## 🚀 Quick Deploy (3 Steps)

### Method 1: Deploy via Vercel CLI (Recommended)

**Step 1: Install Vercel CLI**

```bash
# On Windows (PowerShell):
npm install -g vercel

# On Kali Linux / NetHunter (Termux):
pkg install nodejs
npm install -g vercel
```

**Step 2: Login to Vercel**

```bash
vercel login
```

This opens your browser to authenticate. Use your GitHub, GitLab, or email.

**Step 3: Deploy**

```bash
cd e:\maricha-main\maricha-main
vercel --prod
```

Vercel will:
- Detect the project automatically
- Upload all files (HTML, JS, firmware binaries)
- Give you a live URL like: `https://maricha-flasher.vercel.app`

**Done!** Open that URL on your NetHunter phone's browser.

---

### Method 2: Deploy via Vercel Web Dashboard

1. Go to [vercel.com](https://vercel.com) and sign in
2. Click **"Add New Project"** → **"Import Git Repository"**
3. If your project is not on GitHub yet:
   - Click **"Import Third-Party Git Repository"**
   - Or simply drag and drop the entire `maricha-main` folder
4. Vercel auto-detects settings from `vercel.json`
5. Click **"Deploy"**

Your site will be live at `https://your-project-name.vercel.app`

---

## 📱 Access from Kali NetHunter Phone

Once deployed:

1. Open **Chrome/Brave/Firefox** on your NetHunter phone
2. Go to your Vercel URL: `https://maricha-flasher.vercel.app`
3. Connect ESP32 via USB-OTG cable to your phone
4. Click **⚡ Connect & Flash MARICHA**
5. Select `/dev/ttyUSB0` or `/dev/ttyACM0`
6. Flash complete!

Then:
- Connect to `Maricha-XXXX` Wi-Fi (password: `12345678`)
- Open `http://192.168.4.1` in your phone browser
- Use the **📱 Phone Popup** tab to control BLE profiles
- Monitor everything from NetHunter

---

## 🔧 Project Structure

```
maricha-main/
├── index.html              # Redirect to web-flasher.html
├── web-flasher.html        # Main flasher interface
├── esptool-bundle.js       # Offline esptool library
├── vercel.json             # Vercel deployment config
├── package.json            # Project metadata
├── firmware/
│   ├── esp32-c5-uart.js    # Embedded firmware
│   ├── esp32-c5-usb.js
│   ├── esp32-s3-uart.js
│   ├── esp32-s3-usb.js
│   ├── esp32-wroom-32u-uart.js
│   └── esp32-*/            # Binary .bin files
└── README.md
```

---

## 🌐 Custom Domain (Optional)

After deployment, you can add a custom domain:

1. Go to your Vercel project dashboard
2. **Settings** → **Domains**
3. Add: `maricha.yourdomain.com`
4. Update DNS with Vercel's records

---

## 🛠️ Local Testing Before Deploy

Test locally first:

```bash
# Windows:
python -m http.server 8000

# Kali/NetHunter:
python3 -m http.server 8000
```

Open: `http://localhost:8000/web-flasher.html`

---

## ⚠️ Important Notes

### Web Serial API Requirements
- **Supported Browsers:** Chrome, Edge, Brave, Opera (desktop & Android)
- **NOT supported:** Firefox, Safari (yet)
- **Android Chrome:** Works perfectly with USB-OTG!
- **NetHunter:** Use Chrome or Brave browser

### HTTPS Requirement
Web Serial API requires HTTPS. Vercel provides automatic HTTPS, so this works out of the box.

### Firmware Files
All firmware binaries are embedded as base64 in JavaScript files (`firmware/*.js`), so they load instantly without additional HTTP requests.

---

## 📊 Monitor ESP32 from NetHunter

After flashing and connecting to `Maricha-XXXX` Wi-Fi:

1. Open `http://192.168.4.1` on NetHunter browser
2. Go to **📱 Phone Popup** tab
3. Select a BLE profile (AirTag, Android TV, etc.)
4. Click **▶ Start Advertising**
5. Watch target phones get the popup!

All status updates appear in real-time on your NetHunter screen.

---

## 🔄 Update Deployment

After making changes:

```bash
vercel --prod
```

Vercel automatically:
- Builds the new version
- Deploys it
- Updates the live URL (zero downtime)

---

## 🆘 Troubleshooting

**"Web Serial not supported"**
- Use Chrome/Brave on Android (not Firefox)
- Make sure the site is HTTPS (Vercel provides this)

**"Device not detected"**
- Check USB-OTG cable is working
- Try `ls /dev/ttyUSB*` in Termux to confirm device shows up
- Grant Chrome USB permissions in Android settings

**"Firmware not loading"**
- Check browser console (F12) for errors
- Ensure `firmware/*.js` files are uploaded to Vercel

---

**Deployed by TechChip · MARICHA v1.2.0**
