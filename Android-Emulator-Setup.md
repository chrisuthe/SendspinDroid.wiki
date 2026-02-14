# Setting Up Android Emulators for SendspinDroid

This guide walks through creating and configuring Android Virtual Devices (AVDs) in Android Studio to test SendspinDroid.

> **Key thing to know:** Automatic server discovery (mDNS) does not work on emulators. You must use manual server entry. See the [Emulator Networking Guide](Emulator-Networking-Guide) for details.

---

## Prerequisites

- **Android Studio** Ladybug 2024.2+ (or later)
- **Android SDK** with at least API Level 26 (Android 8.0 Oreo)
- **Hardware acceleration** enabled:
  - Intel CPUs: Intel HAXM (install via SDK Manager > SDK Tools)
  - AMD CPUs / Hyper-V: Windows Hypervisor Platform (WHPX)
- **A SendSpin server** running on your host machine or accessible on your network
- **System RAM**: 8 GB minimum, 16 GB recommended

### Verify Hardware Acceleration

Open Android Studio and go to **File > Settings > Appearance & Behavior > System Settings > Android SDK > SDK Tools**. Ensure one of these is installed:
- Intel x86 Emulator Accelerator (HAXM installer)
- Android Emulator Hypervisor Driver (for AMD)

If neither works, the emulator will run in software mode (very slow).

---

## Creating an AVD

### Step 1: Open Device Manager

In Android Studio: **Tools > Device Manager** (or click the phone icon in the toolbar).

Click **Create Virtual Device**.

<!-- Screenshot: images/setup/avd-manager-create.png -->

### Step 2: Choose a Hardware Profile

Pick a device that matches what you want to test:

| Form Factor | Device Profile | Screen | Use Case |
|---|---|---|---|
| Phone | **Pixel 6** | 6.4" 1080x2400 | Primary testing (recommended starting point) |
| Phone | Pixel 3a | 5.6" 1080x2220 | Lower-end device simulation |
| Tablet | Pixel Tablet | 10.95" 2560x1600 | Tablet layout testing |
| TV | Television (1080p) | 55" 1920x1080 | Android TV interface testing |

**Recommendation:** Start with **Pixel 6** for general development. Add a TV profile later if you need to test Android TV / Leanback features.

### Step 3: Select a System Image

You need to pick an Android version (API level) and CPU architecture.

**API Level:**
- **API 26** (Android 8.0) -- the app's minimum. Test here to catch compatibility issues.
- **API 34** (Android 14) -- recommended for day-to-day development. Stable and current.
- **API 35** (Android 15) -- for testing latest platform features.

**CPU Architecture:**
- **x86_64** -- best performance on Intel/AMD desktop CPUs. Use this.
- arm64-v8a -- only needed if debugging ARM-specific behavior.

**Google Play vs Google APIs:**
- "Google APIs" images include Play Services but no Play Store app.
- "Google Play" images include the full Play Store.
- SendspinDroid doesn't require either, but Google APIs can be useful for testing ML Kit (QR scanner).

Click **Download** next to your chosen image if it isn't installed yet, then select it and click **Next**.

### Step 4: Configure AVD Settings

**AVD Name:** Use something descriptive like `Pixel_6_API34_SendSpin`.

**Startup orientation:** Portrait (you can rotate in the emulator).

Click **Show Advanced Settings** to configure:

#### Memory
- **RAM:** 4096 MB (default 2048 is usable but 4096 is smoother)
- **VM Heap:** 256 MB (default is fine)
- **Internal Storage:** 2048 MB (default is fine)

#### Graphics
- **Emulated Performance > Graphics:** Automatic or Hardware - GLES 2.0
- Hardware rendering gives much better performance

#### Camera
- **Front Camera:** Emulated
- **Back Camera:** Emulated
- Emulated cameras are needed if you want to test QR code scanning (you can point the virtual camera at your monitor showing a QR code)

#### Network
Leave defaults:
- **Network Speed:** Full
- **Network Latency:** None

Click **Finish**.

### Step 5: Launch the Emulator

In Device Manager, click the **Play** button next to your new AVD. First boot takes 1-3 minutes. Subsequent boots are faster, especially if you use snapshots.

---

## Connecting to a SendSpin Server

This is the most important section. Emulator networking has quirks you need to know about.

### The `10.0.2.2` Rule

The Android emulator runs in an isolated virtual network. To reach your host machine (where your SendSpin server is running), use the special IP address **`10.0.2.2`**.

| If server is at... | Enter in the app... |
|---|---|
| `localhost:8927` | `10.0.2.2:8927` |
| `127.0.0.1:8927` | `10.0.2.2:8927` |
| `192.168.1.50:8927` (another machine on LAN) | `192.168.1.50:8927` (use the real IP) |

### Why Automatic Discovery Doesn't Work

SendspinDroid uses mDNS (Zeroconf) to find servers on the local network. This relies on multicast UDP packets, which **the emulator's virtual network does not support**.

When you launch the app on an emulator, the Add Server wizard will search for servers and find nothing. This is expected -- not a bug.

### Step-by-Step: Manual Server Entry

1. Launch SendspinDroid on the emulator
2. The Add Server wizard starts automatically (or tap **+** to add a server)
3. Wait for discovery to finish, or tap **Enter server manually**
4. In the address field, type: `10.0.2.2:8927`
   - Replace `8927` with your server's actual port if different
5. If this is a Music Assistant server, check the **"This is Music Assistant"** box
6. Tap **Next** to test the connection

<!-- Screenshot: images/networking/manual-server-entry.png -->

### Connecting to Music Assistant

If your Music Assistant instance runs on the same host machine:

- **SendSpin address:** `10.0.2.2:8927`
- **Music Assistant API** (if prompted): `10.0.2.2:8095`
- Log in with your Music Assistant username and password when prompted

### Using Remote Access (WebRTC)

Remote access via Music Assistant Remote ID works normally on emulators because it uses the internet (not local mDNS):

1. In the Add Server wizard, choose the Remote ID option
2. Enter your 26-character Remote ID
3. Or use the QR scanner (point emulated camera at a QR code on your monitor)

### Using Proxy Connections

HTTP/HTTPS proxy connections also work normally on emulators. Enter your proxy URL (e.g., `https://ma.example.com/sendspin`) in the proxy configuration step.

---

## Touch and Input on the Emulator

The emulator translates mouse input to touch:

| Mouse Action | Touch Equivalent |
|---|---|
| Click | Tap |
| Click and drag | Swipe / scroll |
| Scroll wheel | Vertical scroll |
| Long press (hold click) | Long tap |

### Emulator Toolbar Controls

The floating toolbar on the side of the emulator provides:

- **Power** -- sleep/wake the device
- **Volume Up/Down** -- test hardware volume button integration
- **Rotate** -- switch portrait/landscape (test orientation handling)
- **Screenshot** -- capture a screenshot (saves to desktop)
- **Camera** -- switch virtual camera on/off
- **Extended Controls** (**...**) -- GPS, cellular, battery, sensors, etc.

### Keyboard Shortcuts

- **Ctrl+Shift+S** -- take screenshot
- **Ctrl+Left/Right Arrow** -- rotate device
- **Volume keys** -- mapped to emulator volume (test the app's volume sync)

---

## Installing and Running the App

### From Android Studio

1. Open the SendspinDroid project in Android Studio
2. Select your running emulator from the device dropdown in the toolbar
3. Click **Run** (green play button) or press **Shift+F10**
4. Android Studio builds the debug APK and installs it on the emulator

### From Command Line

Build:
```bash
cd C:\CodeProjects\SendspinDroid\android
.\gradlew.bat assembleDebug
```

Install via ADB:
```bash
adb install app\build\outputs\apk\debug\app-debug.apk
```

### First Launch Checklist

1. Grant **notification permission** when prompted (needed for playback controls)
2. Server discovery will find nothing on emulator -- this is expected
3. Use **manual server entry** with `10.0.2.2:8927`
4. Verify connection succeeds
5. If server is streaming, audio should start playing through emulator speakers

---

## Troubleshooting

### "Connection failed" or timeout
- Verify your SendSpin server is actually running on the host
- Test from host browser: `http://localhost:8927` (should get a WebSocket upgrade response or similar)
- Make sure you're using `10.0.2.2`, not `localhost` or `127.0.0.1`

### "Connection refused"
- **Windows Firewall** may be blocking the emulator's connection to port 8927
- Add a firewall exception: Windows Security > Firewall > Advanced Settings > Inbound Rules > New Rule > Port > 8927 > Allow
- Or temporarily disable the firewall to confirm this is the issue

### No audio
- Check emulator volume (click volume buttons in emulator toolbar)
- Verify the server is actually streaming audio (check server logs)
- Try playing audio in another app on the emulator to confirm audio output works

### App crashes on launch
- Check **Logcat** in Android Studio (View > Tool Windows > Logcat)
- Filter by package: `com.sendspindroid`
- Ensure emulator is API 26+ (the app's minimum SDK)
- Try a clean build: `.\gradlew.bat clean assembleDebug`

### Slow emulator performance
- Enable hardware acceleration (HAXM or WHPX)
- Allocate 4096 MB RAM to the AVD
- Use x86_64 system images (not ARM)
- Close other heavy applications
- Use emulator snapshots to skip cold boot

### QR scanner shows black screen
- Ensure AVD has emulated cameras enabled (check AVD settings)
- Grant camera permission when the app asks
- Alternative: type the Remote ID manually instead of scanning

---

## Tips

### Use Snapshots for Fast Restarts

After you've installed the app and configured a server connection:

1. In emulator controls, click **...** (Extended Controls)
2. Go to **Snapshots**
3. Click **Take Snapshot** and name it (e.g., "App configured")
4. Next time you launch, load the snapshot to skip setup

### Multi-Emulator Testing

To test synchronized multi-room playback:

1. Create 2-3 AVDs with different names
2. Launch them all simultaneously
3. Connect each to the same SendSpin server at `10.0.2.2:8927`
4. Each emulator appears as a separate player on the server
5. Group them together and verify synchronized playback

> **Note:** Emulator audio won't be perfectly synchronized due to host audio stack variability. This is useful for UI testing, not audio sync verification. Use physical devices for sync testing.

### Network Condition Simulation

Launch the emulator with simulated poor network conditions:

```bash
emulator -avd Pixel_6_API34_SendSpin -netdelay 100
emulator -avd Pixel_6_API34_SendSpin -netspeed edge
```

This is useful for testing the app's reconnection logic and buffering behavior.
