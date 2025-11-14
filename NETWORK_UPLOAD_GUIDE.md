# Network Upload Setup Guide

## Overview
Your Android app can now upload processed edge detection frames to your web viewer in real-time!

## Quick Setup (3 Steps)

### 1. Find Your PC's IP Address
On your Windows PC, open PowerShell and run:
```powershell
ipconfig
```
Look for "IPv4 Address" under your active network adapter (WiFi or Ethernet).  
Example: `192.168.1.3`

### 2. Update Android App
Edit `MainActivity.kt` line ~77:
```kotlin
val serverIp = "192.168.1.3" // Change to YOUR PC's IP!
```

### 3. Start the Servers
In the `web/` folder, run:
```powershell
npm run dev
```
This starts:
- Static web server: http://localhost:8080
- Upload server: http://YOUR-IP:9000/upload
- WebSocket server: ws://localhost:8081

## How to Use

### On Your PC:
1. **Start servers** (if not already running):
   ```powershell
   cd web
   npm run dev
   ```

2. **Open the receiver page**:
   - Navigate to: http://localhost:8080/network-receiver.html
   - Click **"Start WebSocket"** button
   - Status should show "WebSocket Connected" in blue

### On Your Android Device:
1. **Build and install** the app in Android Studio
2. **Grant camera permission** when prompted
3. **Tap "Start Upload"** button (green button at bottom)
4. Processed frames will now stream to your web viewer!

## Features

### Android App:
- **"Show Raw Feed" / "Show Edge Detection"** - Toggle processing mode
- **"Start Upload" / "Stop Upload"** - Enable/disable network streaming
- **Automatic rate limiting** - Uploads every 10th frame (~2-3 FPS) to avoid network overload
- **Auto-scaling** - Frames downscaled to 640px max dimension for efficiency
- **JPEG compression** - 80% quality for smaller network payload

### Web Viewer:
- **Real-time display** - Frames appear instantly via WebSocket
- **FPS counter** - Shows actual frame rate
- **Frame counter** - Total frames received
- **Resolution display** - Shows image dimensions
- **Connection status** - Visual indicator

## Network Requirements

### Same Network:
- **Android device** and **PC** must be on the **same WiFi network**
- PC's firewall must allow incoming connections on ports **9000** and **8081**

### Windows Firewall (if needed):
```powershell
# Allow Node.js through firewall
New-NetFirewallRule -DisplayName "AndroidVenture Upload" -Direction Inbound -LocalPort 9000,8081 -Protocol TCP -Action Allow
```

## Performance Tips

### Android:
- Frames are uploaded at ~2-3 FPS (every 10th frame)
- Local display runs at full speed (~20-30 FPS)
- Change `UPLOAD_EVERY_N_FRAMES` in MainActivity.kt to adjust rate

### Network:
- Use strong WiFi signal for best results
- 5GHz WiFi preferred over 2.4GHz
- Keep devices close to router

## Troubleshooting

### "Upload failed" messages on Android:
1. Verify PC IP address is correct in MainActivity.kt
2. Check both devices are on same WiFi network
3. Ensure servers are running (`npm run dev`)
4. Try disabling PC firewall temporarily

### Web viewer shows "Disconnected":
1. Click "Start WebSocket" button
2. Refresh the page if needed
3. Check terminal shows "WebSocket server listening on ws://localhost:8081"

### No frames appearing:
1. Tap "Start Upload" on Android (button turns to "Stop Upload")
2. Verify you see "Upload enabled to X.X.X.X" toast on Android
3. Check web browser console (F12) for errors
4. Look at Node server terminal for incoming POST requests

## File Changes Summary

### New Files:
- `app/src/main/java/com/androidventure/edgedetector/FrameUploader.kt` - Network upload handler
- `web/server.js` - HTTP + WebSocket server
- `web/network-receiver.html` - Frame viewer page
- `web/test-ws.js` - WebSocket test client

### Modified Files:
- `app/build.gradle` - Added OkHttp dependency
- `app/src/main/AndroidManifest.xml` - Added INTERNET permission
- `app/src/main/java/com/androidventure/edgedetector/MainActivity.kt` - Added upload logic
- `app/src/main/res/layout/activity_main.xml` - Added upload button
- `web/package.json` - Added server scripts and dependencies

## Architecture

```
┌──────────────┐                    ┌──────────────┐
│   Android    │   HTTP POST        │    Node.js   │
│     App      │ ─────────────────> │    Server    │
│              │  (JPEG base64)     │  (port 9000) │
└──────────────┘                    └──────┬───────┘
                                           │
                                           │ WebSocket
                                           │ broadcast
                                           │
                                    ┌──────▼───────┐
                                    │   Browser    │
                                    │   (viewer)   │
                                    │  (port 8081) │
                                    └──────────────┘
```

## Next Steps

1. Update the IP address in MainActivity.kt
2. Build and run the Android app
3. Open the web viewer
4. Tap "Start Upload" and watch your processed frames appear in real-time! 🚀

---
**Happy Streaming!** 📱 → 🌐
