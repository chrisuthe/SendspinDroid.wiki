# Settings and Features

Open **Settings** with the **gear icon** on the server list, or from Now Playing with the **menu** (three dots) > **App Settings**. Settings are the same on phones, tablets and TVs, and take effect as soon as you change them.

## Player

### Player Name

The name your server shows for this device. You set it in the welcome dialog the first time you open the app; it starts out as the device's model name. Tap to change it -- for example "Kitchen Tablet" or "Living Room TV". If a server is connected, the player reconnects under the new name.

## Pairing

The pairing token and its QR code, the **Client ID**, the result of the **Last pairing attempt**, your **Paired servers**, and the **Dynamic pairing code** switch. See [Pairing](Pairing) for how to use them.

## Display

### Full Screen Mode

Hides the status bar and navigation bar. Swipe in from the edge of the screen to bring them back for a moment.

### Keep Screen On

Keeps the screen from dimming or turning off **while audio is playing**. Useful for a tablet used as a now-playing display.

### Layout Mode

The app picks its layout for phones, tablets and TVs by itself (**Auto**). Choose **Head Unit** for a car head unit display: one row of large controls, no volume slider.

### Theme

**System** (follow the device's light or dark setting), **Light** or **Dark**. On Android 12 and newer, the colors also follow your wallpaper (Material You).

## Audio Sync

<p align="center"><img src="images/settings/settings-audio-phone.png" width="300" alt="Theme, Audio Sync and Performance settings"></p>

### Manual Sync Offset

Fine-tunes this player's timing against the other players. If it plays slightly ahead of or behind other speakers in the group -- for example because of a soundbar or receiver that adds its own delay -- adjust it:

- Tap **-** or **+** to change it by 10 milliseconds
- Tap the value to type an exact offset, from -5000 to +5000 ms
- Positive values delay playback; negative values advance it

Changes apply straight away, so you can adjust while listening. Most players never need it. If your server sets an offset for this player (Music Assistant can), the server's value is used for the rest of the connection, unless you change it here.

### Preferred Audio Codec

The audio format the player asks the server for:

| Codec | Quality | Data use |
|---|---|---|
| **Opus** (default) | Excellent, compressed (lossy) | Low |
| **FLAC** | Lossless | Medium |
| **PCM** | Lossless, uncompressed | High |

A codec this device can't play is greyed out with "Not available on this device". PCM always works. If you change the codec during playback, the app tells the server straight away.

## Performance

### Low Memory Mode

Uses less memory by skipping album artwork and keeping a smaller audio buffer. Use it on older or low-end devices, especially when you control playback from the server anyway. It is turned on automatically on devices with 2 GB of memory or less.

Changing it needs a restart: choose **Restart Now** or **Later**.

### High Power Mode

For always-on devices, such as a wall tablet or a TV. While connected, it keeps WiFi, the CPU and the screen awake to prevent disconnections. It uses more power.

When it is on, a row below it shows whether Android's battery optimization still limits the app. If it does, tap the row and allow the exemption for the most reliable connection.

### Auto-Start on Boot

Starts the player when the device boots, so a server can find it without anyone opening the app:

- **Waiting for a server** (the default mode): it starts waiting for a server to connect.
- **Searching for servers**: it connects to your default server. Set a default first: long-press a server in the server list and choose **Set as default**.

On Android 15 and newer, the app can't start its player service at boot. Instead, it posts a notification -- **Tap to start waiting for a server**, or **Tap to connect to** *server* -- and starts when you tap it.

## Diagnostics & Feedback

<p align="center"><img src="images/settings/settings-diagnostics-phone.png" width="300" alt="Diagnostics and About settings"></p>

### Help improve connection reliability

Off by default. When on, the app anonymously shares how network handoffs turn out -- no addresses, names or logs. **Reset anonymous ID** makes a new random ID.

### Log Level

How much the app writes to its log files: **Off**, **Error**, **Warn** (default), **Info**, **Debug** or **Verbose**. The current size of the logs is shown below.

### Report a problem

Opens a share sheet with redacted diagnostics -- the logs plus a snapshot of **Stats for Nerds** -- and a link to a pre-filled GitHub issue. Use this to report a bug.

To capture a problem in detail:

1. Set **Log Level** to **Debug**
2. Reproduce the problem
3. Tap **Report a problem** (or **Export Debug Logs** to just share the logs)

### Export Debug Logs

Shares the log files, for example by email. Server names and network addresses are removed first.

### Clear Logs

Deletes all stored log files.

## About

### Version

The installed version of the app.

---

## Additional Features

### Stats for Nerds

Live diagnostics for the current connection, refreshed twice a second. Open it from the Now Playing **menu** > **Stats for Nerds**.

![Stats for Nerds](images/settings/stats-tablet.png)

The line at the top sums up the sync state: *In sync*, *In sync, correcting*, *Settling*, *Out of sync* or *Not connected*. Below it:

| Section | Shows |
|---|---|
| **Sync** | How far this player is from where it should be, and the manual offset |
| **Clock** | Whether the clock is synchronized with the server, its drift and uncertainty |
| **Correction** | Frames dropped or inserted to stay in sync, re-anchors and underruns |
| **Buffer** | How much audio is queued, and the chunks received, played and dropped |
| **Protocol** | The server, its address, who opened the connection, encryption and pairing state, and the stream format |
| **Network** | Network type, quality and WiFi signal |
| **Reconnects** | Reconnection history (only after a drop) |

### Notification and Lock Screen

While connected, the media notification and lock screen show the track and its controls -- **Play/Pause**, **Previous**, **Next** and seeking, each when the server supports it. Bluetooth headset buttons work too. When nothing is playing, the notification shows the connection state: *Connected to* *server*, *Waiting for a server to connect*, *Reconnecting...*

### Android TV

The app runs on Android TV and appears in the TV launcher. It uses the same screens as on a phone, laid out for the big screen: move between controls with the D-pad (the selected one is outlined and slightly enlarged), use the remote's media keys to play, pause and skip, and its volume keys to change this player's volume.

### Android Auto

Android Auto shows a **Connect** list of your saved servers, plus the servers the player finds in search mode. Pick one to connect, then use the car's playback controls. There is no music library or voice search in Android Auto: choose what to play in your server.

### Crash Reports

If the app closed unexpectedly, it says so the next time you open it: **SendSpin closed unexpectedly last time**. Tap **Report** to send a report.
