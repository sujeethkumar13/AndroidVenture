# 🎥 AndroidVenture - Real-Time Edge Detection Viewer

[![Android](https://img.shields.io/badge/Platform-Android-green.svg)](https://developer.android.com/)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.x-blue.svg)](https://opencv.org/)
[![OpenGL ES](https://img.shields.io/badge/OpenGL_ES-2.0-orange.svg)](https://www.khronos.org/opengles/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue.svg)](https://www.typescriptlang.org/)

A high-performance Android application that captures camera frames, processes them using **OpenCV C++** via **JNI/NDK**, and displays the output on an **ImageView**. Features **real-time network streaming** to a web viewer for remote monitoring and debugging.

## 📸 Screenshots

### Android App
<div align="center">
  <img src="docs/android-edge-detection.jpg" width="30%" alt="Edge Detection Mode" />
  <img src="docs/android-raw-feed.jpg" width="30%" alt="Raw Camera Feed" />
  <img src="docs/android-upload.jpg" width="30%" alt="Network Upload" />
</div>

*Left: Edge detection (25-30 FPS) | Center: Raw camera feed | Right: Network upload active*

### Web Viewer
<div align="center">
  <img src="docs/web-viewer-edges.png" width="45%" alt="Web Viewer - Edge Detection" />
  <img src="docs/web-viewer-grayscale.png" width="45%" alt="Web Viewer - Grayscale" />
</div>

*Live frame streaming from Android to web browser via WebSocket (~1 FPS)*

## ✅ Features Implemented

### Android Application
- ✅ **Camera2 API Integration** - Real-time camera frame capture with ImageReader
- ✅ **OpenCV C++ Processing** - Canny edge detection implemented natively via JNI
- ✅ **Portrait Mode** - 9:16 aspect ratio optimized for mobile viewing
- ✅ **Background Processing** - Dedicated HandlerThread for frame processing
- ✅ **Frame Skipping** - Smart skip mechanism to maintain UI responsiveness
- ✅ **Toggle Mode** - Switch between edge detection and raw camera feed
- ✅ **FPS Counter** - Real-time performance monitoring (25-30 FPS)
- ✅ **Network Upload** - Stream processed frames to web viewer via HTTP/WebSocket
- ✅ **Rate Limiting** - Configurable upload frequency (~1 FPS) to conserve bandwidth

### Web Viewer
- ✅ **Real-time Display** - Canvas-based rendering of live frames via WebSocket
- ✅ **Dual Mode Support** - View both edge detection and grayscale frames
- ✅ **Statistics Dashboard** - FPS, resolution, frame count, connection status
- ✅ **Webcam Demo** - Built-in webcam edge detection for testing
- ✅ **Node.js Backend** - HTTP POST endpoint and WebSocket broadcast server
- ✅ **Auto-reconnect** - Resilient WebSocket connection management

## 🏗️ Architecture

### Project Structure

```
AndroidVenture/
├── app/                          # Android application
│   ├── src/main/
│   │   ├── java/com/androidventure/edgedetector/
│   │   │   ├── MainActivity.kt          # Main activity with camera & upload
│   │   │   ├── CameraManager.kt         # Camera2 API handler
│   │   │   └── FrameUploader.kt         # Network upload via OkHttp
│   │   ├── cpp/                         # Native C++ code
│   │   │   ├── CMakeLists.txt           # CMake build configuration
│   │   │   ├── native-lib.cpp           # JNI entry point
│   │   │   ├── edge_processor.h         # Edge detection header
│   │   │   └── edge_processor.cpp       # OpenCV processing logic
│   │   ├── res/                         # Android resources
│   │   │   ├── layout/
│   │   │   │   └── activity_main.xml    # UI with ImageView & controls
│   │   │   └── xml/
│   │   │       └── network_security_config.xml  # HTTP cleartext config
│   │   └── AndroidManifest.xml
│   └── build.gradle                     # App-level build config
├── web/                          # Web viewer & backend
│   ├── src/                              # TypeScript source (optional)
│   │   ├── index.ts
│   │   ├── frameRenderer.ts
│   │   ├── statsManager.ts
│   │   └── types.ts
│   ├── index.html                       # Webcam demo page
│   ├── network-receiver.html            # Live frame viewer
│   ├── app.js                           # Standalone viewer script
│   ├── server.js                        # Node.js HTTP + WebSocket server
│   ├── styles.css                       # Styling
│   ├── package.json                     # NPM configuration
│   └── tsconfig.json                    # TypeScript config
├── build.gradle                  # Project-level build config
├── settings.gradle
├── README.md                     # This file
└── NETWORK_UPLOAD_GUIDE.md       # Detailed network setup guide
```

### Data Flow

#### Local Processing Pipeline
```
┌─────────────────┐
│  Camera2 API    │ Captures YUV420 frames (portrait 9:16)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   ImageReader   │ Provides byte array callback
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ HandlerThread   │ Background processing thread
│  (frame skip)   │ AtomicBoolean gate prevents overload
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   JNI Bridge    │ Transfers byte array to native
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  OpenCV C++     │ Processes with Canny edge detection
│  - YUV→BGR      │ • Downscale to 480px width
│  - Resize       │ • INTER_NEAREST for speed
│  - Canny(50,150)│ • Fast thresholds
│  - BGR→RGBA     │ • Output format for Android
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  JNI Bridge     │ Returns processed RGBA byte array
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   ImageView     │ Converts to Bitmap (ARGB_8888)
│  (UI Thread)    │ Displays on screen (25-30 FPS)
└─────────────────┘
```

#### Network Upload Pipeline
```
┌─────────────────┐
│   Processed     │ Every 30th frame (~1 FPS)
│    Bitmap       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ FrameUploader   │ • Copy bitmap (prevent conflicts)
│   (OkHttp)      │ • Downscale to 640px max
│                 │ • Compress to JPEG (80% quality)
│                 │ • Encode to base64
└────────┬────────┘
         │
         │ HTTP POST
         ▼
┌─────────────────┐
│  Node.js Server │ • Receives JSON {"image": "data:..."}
│  (Express)      │ • Stores latest frame
│  Port 9000      │ • Broadcasts via WebSocket
└────────┬────────┘
         │
         │ WebSocket
         ▼
┌─────────────────┐
│  Web Browser    │ • Receives frame message
│  (WebSocket)    │ • Decodes base64 → Image
│  Port 8081      │ • Renders on Canvas
│                 │ • Updates FPS stats
└─────────────────┘
```

### Key Components

#### 1. **MainActivity.kt**
- Manages app lifecycle and permissions
- Coordinates camera, processing, and network upload
- Handles UI controls (toggle mode, start/stop upload)
- Background processing with HandlerThread
- Frame skipping with AtomicBoolean gates
- FPS calculation and display

#### 2. **CameraManager.kt**
- Implements Camera2 API with ImageReader
- Configures for YUV420_888 format
- Selects optimal preview size (prefers 9:16 portrait ~720×1280)
- Provides frame callback with NV21 byte array

#### 3. **FrameUploader.kt**
- OkHttp-based network client
- Bitmap → JPEG → Base64 encoding
- Auto-scaling to 640px max dimension
- Async upload with success/failure callbacks
- Connection pooling and timeout management

#### 4. **edge_processor.cpp**
- YUV420 (NV21) → BGR conversion
- Downscale to width 480px (INTER_NEAREST for speed)
- Canny edge detection (thresholds: 50, 150)
- RGBA output for Android Bitmap

#### 5. **server.js (Node.js Backend)**
- Express HTTP server (port 9000) for POST /upload
- WebSocket server (port 8081) for live broadcasting
- Stores latest frame and pushes to all connected clients
- CORS enabled for cross-origin requests

#### 6. **network-receiver.html (Web Viewer)**
- WebSocket client connection management
- Canvas-based image rendering
- Real-time statistics (FPS, resolution, frame count)
- Connection status indicator

## ⚙️ Setup Instructions

### Prerequisites

1. **Android Studio** (Flamingo or later)
2. **Android NDK** (25.x or later)
3. **CMake** (3.22.1 or later)
4. **OpenCV Android SDK** (4.x)
5. **Node.js** (18.x or later) - for web viewer
6. **Git** for version control

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/AndroidVenture.git
cd AndroidVenture
```

### Step 2: Download OpenCV Android SDK

1. Download OpenCV Android SDK from [opencv.org](https://opencv.org/releases/)
2. Extract the SDK
3. Create directory: `app/src/main/cpp/opencv/`
4. Copy the `sdk` folder into it:
   ```
   app/src/main/cpp/opencv/sdk/
   ```

### Step 3: Open in Android Studio

1. Launch Android Studio
2. Open the `AndroidVenture` project
3. Wait for Gradle sync to complete
4. Accept SDK licenses if prompted

### Step 4: Configure NDK

1. Go to **File → Project Structure → SDK Location**
2. Ensure Android NDK location is set
3. If not, download via **Tools → SDK Manager → SDK Tools → NDK**

### Step 5: Build and Run

1. Connect an Android device or start an emulator
2. Click **Run** (Shift+F10) or use:
   ```bash
   ./gradlew assembleDebug
   adb install app/build/outputs/apk/debug/app-debug.apk
   ```

### Step 6: Setup Web Viewer & Backend

```bash
cd web
npm install
```

To start both the static web server and the Node.js backend:
```bash
npm run dev
```

This will start:
- **Static server**: http://localhost:8080 (for HTML pages)
- **HTTP upload server**: http://0.0.0.0:9000 (accepts POST /upload)
- **WebSocket server**: ws://0.0.0.0:8081 (broadcasts frames)

Visit:
- Webcam demo: `http://localhost:8080/index.html`
- Network receiver: `http://localhost:8080/network-receiver.html`

### Step 7: Configure Network Upload (Optional)

To enable frame streaming from Android to web:

1. **Find your PC's IP address**:
   ```powershell
   ipconfig
   ```
   Look for "IPv4 Address" (e.g., `192.168.1.3`)

2. **Update MainActivity.kt** (line ~85):
   ```kotlin
   val serverIp = "192.168.1.3" // Change to YOUR PC's IP
   ```

3. **Ensure both devices are on the same WiFi network**

4. **Rebuild and run the Android app**

5. **Open network receiver**: http://localhost:8080/network-receiver.html

6. **Click "Start WebSocket"** on the web page

7. **Tap "Start Upload"** on the Android app

See [NETWORK_UPLOAD_GUIDE.md](NETWORK_UPLOAD_GUIDE.md) for detailed troubleshooting.

## 📱 Usage

### Android App

1. **Launch the app** - Grant camera permission when prompted
2. **View live edge detection** - Camera feed processes in real-time at 25-30 FPS
3. **Toggle modes** - Tap "Show Raw Feed" / "Show Edge Detection" to switch
4. **Monitor FPS** - Bottom UI shows real-time performance: `FPS: 25.9 (30ms)`
5. **Start network upload** (optional):
   - Tap green "Start Upload" button
   - Frames stream to web viewer at ~1 FPS
   - Button changes to "Stop Upload"

### Web Viewer

**Webcam Demo** (`index.html`):
1. Visit http://localhost:8080/
2. Click "Start" to access your webcam
3. Toggle between edge detection and grayscale
4. View real-time FPS and processing stats

**Network Receiver** (`network-receiver.html`):
1. Visit http://localhost:8080/network-receiver.html
2. Click "Start WebSocket" to connect
3. Status changes to "WebSocket Connected" (blue)
4. Frames from Android app appear automatically
5. View statistics: FPS, resolution, frame count

### Backend Server

Start the backend:
```bash
cd web
npm run dev
```

Or start individually:
```bash
# Static web server
npx http-server . -p 8080

# Backend server (separate terminal)
node server.js
```

## 🔧 Customization

### Adjust Canny Thresholds

Edit `app/src/main/cpp/edge_processor.cpp`:

```cpp
// Change thresholds (lower, upper)
cv::Canny(blurred, edges, 50, 150);  // Current values
// Try: cv::Canny(blurred, edges, 30, 100);  // More edges
// Try: cv::Canny(blurred, edges, 100, 200); // Fewer edges
```

### Change Camera Resolution

Edit `app/src/main/java/com/androidventure/edgedetector/CameraManager.kt`:

```kotlin
private const val MAX_PREVIEW_WIDTH = 1080    // Current: 1080
private const val MAX_PREVIEW_HEIGHT = 1920   // Current: 1920
```

### Adjust Network Upload Rate

Edit `app/src/main/java/com/androidventure/edgedetector/MainActivity.kt`:

```kotlin
private val UPLOAD_EVERY_N_FRAMES = 30  // Current: every 30th frame (~1 FPS)
// Try: 15 for ~2 FPS
// Try: 60 for ~0.5 FPS
```

### Modify Image Quality for Upload

Edit `app/src/main/java/com/androidventure/edgedetector/FrameUploader.kt`:

```kotlin
private const val JPEG_QUALITY = 80           // Current: 80%
private const val MAX_FRAME_DIMENSION = 640   // Current: 640px
```

## 🧪 Testing

### Test on Physical Device
```bash
./gradlew connectedAndroidTest
```

### Debug Native Code
```bash
# Enable native debugging in Android Studio
Run → Edit Configurations → Debugger → Debug Type → Dual (Java + Native)
```

### Test Web Viewer
```bash
cd web
npm run build
npm run serve
```

## 📊 Performance Metrics

| Device | Resolution | Local FPS | Processing Time | Upload FPS | Network Latency |
|--------|------------|-----------|-----------------|------------|-----------------|
| Test Device | 480x360 | 25-30 | 16-30ms | ~0.8 | 100-200ms |

**Note**: Performance measured with portrait orientation (9:16 aspect). Network upload rate is intentionally limited to ~1 FPS to conserve bandwidth. Local processing maintains 25-30 FPS.

## 🐛 Troubleshooting

### Issue: CMake Error - OpenCV Not Found
**Solution**: Ensure OpenCV SDK is correctly placed in `app/src/main/cpp/opencv/sdk/`

### Issue: App Crashes on Launch
**Solution**: 
1. Check camera permissions in AndroidManifest.xml
2. Verify NDK is properly installed
3. Check Logcat for native crashes

### Issue: Black Screen
**Solution**: 
1. Ensure device has a working camera
2. Check camera permissions in AndroidManifest.xml
3. Verify Camera2 API support on device
4. Check Logcat for ImageReader errors

### Issue: Low FPS
**Solution**: 
1. Reduce camera resolution in CameraManager.kt
2. Optimize Canny parameters (increase thresholds)
3. Check device thermal throttling
4. Disable network upload to isolate issue

### Issue: Network Upload Fails
**Solution**:
1. Verify both devices on same WiFi network
2. Check server is running: `node server.js` should show "listening on..."
3. Confirm PC IP address in MainActivity.kt matches `ipconfig` output
4. Check Android Logcat for "Upload failed" messages
5. Ensure network_security_config.xml allows cleartext traffic
6. Try disabling Windows Firewall temporarily

### Issue: Web Viewer Shows "Disconnected"
**Solution**:
1. Ensure Node server is running (`npm run dev`)
2. Click "Start WebSocket" button on the web page
3. Check browser console (F12) for WebSocket errors
4. Verify port 8081 is not blocked by firewall

### Issue: "executor rejected" Error
**Solution**:
- Already fixed! Upload rate is limited to every 30th frame
- If still occurring, increase `UPLOAD_EVERY_N_FRAMES` to 60

## 🧠 Technical Decisions

### Why Camera2 API?
- Modern API with better control over capture parameters
- Direct access to YUV frames for efficient processing
- Supports advanced features (manual focus, exposure control)
- Better performance than deprecated Camera API

### Why OpenCV C++?
- Maximum performance for computationally intensive image processing
- Access to full OpenCV functionality (600+ functions)
- Efficient memory management with native code
- No Java/Kotlin overhead for pixel manipulation

### Why ImageView Instead of OpenGL ES?
- **Simpler implementation**: Direct bitmap rendering without shader complexity
- **Easier debugging**: Standard Android View hierarchy
- **Sufficient performance**: 25-30 FPS meets requirements
- **Better compatibility**: Works on all Android devices without GPU requirements
- **Development speed**: Faster iteration without OpenGL state management

### Why Network Upload Feature?
- **Remote monitoring**: View camera feed from any web browser
- **Debugging**: Inspect processed frames without ADB
- **Multi-viewer support**: Multiple clients can view same stream
- **Cross-platform**: Web-based viewer works on any OS

### Why Rate-Limited Upload (~1 FPS)?
- **Bandwidth conservation**: Prevents network saturation
- **Battery efficiency**: Reduces power consumption
- **Server scalability**: Prevents overwhelming backend
- **Sufficient for monitoring**: 1 FPS adequate for debugging/inspection

### Why WebSocket for Broadcasting?
- **Real-time**: Low-latency frame delivery
- **Bi-directional**: Allows future control commands (zoom, focus, etc.)
- **Efficient**: Push-based vs polling
- **Multiple clients**: Broadcast to many viewers simultaneously

## 📚 Learning Resources

- [Android Camera2 API](https://developer.android.com/training/camera2)
- [OpenCV Documentation](https://docs.opencv.org/)
- [OpenGL ES Guide](https://www.khronos.org/opengles/)
- [JNI Specification](https://docs.oracle.com/javase/8/docs/technotes/guides/jni/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**Sujeeth Kumar D S**
- GitHub: [@sujeethkumar13](https://github.com/sujeethkumar13)
- LinkedIn: [Sujeeth Kumar](https://www.linkedin.com/in/sujeeth-kumar-316835311/)

## 🙏 Acknowledgments

- OpenCV team for the excellent computer vision library
- Khronos Group for OpenGL ES specification
- Android development community

---

**Built with ❤️ for the RnD Intern Assessment**

*Duration: 3 Days | Tech Stack: Android, OpenCV C++, OpenGL ES 2.0, JNI/NDK, TypeScript*
