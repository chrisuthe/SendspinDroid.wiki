# Settings and Features

Access settings by tapping the overflow menu (three dots) and selecting **App Settings**.

## Player

### Player Name

Customize the name that appears on the server for this device. By default, it uses your device's model name. You might change it to something like "Chris's Phone" or "Kitchen Tablet."

## Display

### Full Screen Mode

Hides the system status bar and navigation bar for a distraction-free experience. The app fills the entire screen.

### Keep Screen On

Prevents the screen from dimming or turning off while the app is open. Useful if you want album art always visible, for example on a tablet used as a display.

### Mini Player Position

Choose where the mini player bar appears:

- **Bottom** (default) -- below the content area
- **Top** -- above the content area

## Audio

### Sync Offset

Fine-tune audio synchronization with other players. If this device plays slightly ahead or behind other speakers in the group, adjust the offset:

- Tap **+** or **-** to adjust by 10 milliseconds
- Tap the value to type a specific offset
- Positive values delay playback; negative values advance it

Most users won't need to change this. It's useful when speakers in different rooms have different built-in latencies.

### Preferred Codec

Choose your audio format:

| Codec | Quality | Bandwidth | Best For |
|---|---|---|---|
| **Opus** | Excellent (lossy) | Low | Cellular data, Bluetooth, remote connections |
| **FLAC** | Lossless | High | WiFi, critical listening |

The server must support the codec you select. If your preferred codec isn't available, the app falls back gracefully.

### Network-Specific Codecs

You can set different codecs for different networks:

- **WiFi Codec** -- Used when connected to WiFi or Ethernet
- **Cellular Codec** -- Used when on mobile data

A common setup: FLAC on WiFi (best quality), Opus on cellular (saves data).

The app switches automatically when your network changes.

## Performance

### Low Memory Mode

Reduces memory usage for older or lower-end devices. Enable this if you experience crashes or sluggish performance. Requires an app restart to take effect.

### High Power Mode

Requests exemption from Android's battery optimization. This helps the app maintain a reliable connection and uninterrupted playback, especially when the screen is off.

When you enable this:
- The app asks Android to stop limiting its background activity
- A system dialog may appear asking you to confirm
- The setting shows your current battery optimization status

> **Tip:** If playback stops when your screen turns off, enabling High Power Mode usually fixes it.

## Debug

### Debug Logging

Turn on detailed logging for troubleshooting. When enabled, the app records connection events, protocol messages, and sync diagnostics.

The setting shows how many log samples have been collected.

### Export Logs

Share your debug logs via email, messaging, or file manager. This is useful when reporting issues -- the logs help diagnose problems.

1. Enable Debug Logging
2. Reproduce the issue
3. Tap **Export Logs**
4. Choose how to share (email, etc.)

## About

### Version

Shows the current app version number.

---

## Additional Features

These features don't have settings but are worth knowing about.

### Android Auto

SendSpin Player works with Android Auto. When your phone is connected to a compatible car display:

- Browse your music library from the car screen
- Playback controls on the car display
- Voice commands via Google Assistant

No configuration needed -- it works automatically when you connect to your car.

### Android TV

The app supports Android TV with a Leanback interface:

- Navigate with your remote control (D-pad)
- Full library browsing and playback controls
- Optimized layout for large screens

Install the APK on your Android TV device the same way as a phone.

### Notification Controls

When audio is playing, a persistent notification provides:

- Play / Pause
- Previous / Next track
- Track title and album art

These controls also appear on the lock screen and can be used with Bluetooth headset buttons.

### Stats for Nerds

For the curious: while connected, you can view real-time synchronization diagnostics showing clock offset, sync error, buffer state, and other technical details about the audio stream.

Access it from the overflow menu while connected to a server.

### Material You Theming

On Android 12 and higher, the app's colors automatically adapt to match your wallpaper (Material You dynamic colors). Both light and dark themes are supported and follow your system setting.
