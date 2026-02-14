# Getting Started

This guide walks you through installing SendSpin Player and connecting to your server for the first time.

## Installing the App

SendSpin Player is available as an APK from GitHub. It is not on the Play Store.

1. On your Android device, open your browser and go to the [Releases page](https://github.com/chrisuthe/SendspinDroid/releases)
2. Download the latest `.apk` file
3. Open the downloaded file
4. When prompted, tap **Settings** and enable **Allow from this source**
5. Go back and tap **Install**

<!-- Screenshot: images/getting-started/install-apk.png -->

> You only need to allow installation from your browser once. Future updates follow the same download-and-install process.

## Connecting to a Server

When you first open the app, the **Add Server** wizard starts automatically.

### Automatic Discovery

If your SendSpin server is on the same WiFi network, the app will find it automatically. Discovered servers appear in a list -- just tap one to select it.

<!-- Screenshot: images/getting-started/server-discovery.png -->

### Manual Entry

If your server doesn't appear (or you know the address), tap **Enter server manually** and type your server's address and port, for example:

```
192.168.1.100:8927
```

If your server is running Music Assistant, check the **"This is a Music Assistant server"** box. This enables library browsing, search, playlists, and more.

<!-- Screenshot: images/getting-started/manual-entry.png -->

### Testing the Connection

After selecting or entering a server, the wizard tests the connection. You'll see a green checkmark on success. If it fails, double-check:

- Your phone and server are on the same WiFi network
- The server address and port are correct
- The SendSpin server is running

### Music Assistant Login

If you checked "This is a Music Assistant server," the wizard asks for your Music Assistant credentials:

- **Username** and **Password** -- your Music Assistant login
- **Port** -- usually `8095` (the default)

Tap **Test Connection** to verify.

<!-- Screenshot: images/getting-started/ma-login.png -->

### Saving Your Server

On the final step, give your server a name (for example, "Home" or "Living Room") and tap **Save**. You can also set it as your default server so the app connects to it automatically on launch.

## The Main Screen

Once connected, you'll see the main app interface:

### Mini Player

A compact bar appears at the bottom (or top, depending on your settings) showing:

- Album artwork
- Server name with an animated indicator when playing
- Track title and artist
- Stop and Play/Pause buttons
- Volume slider

Tap the mini player to expand to the full **Now Playing** screen.

<!-- Screenshot: images/getting-started/mini-player.png -->

### Now Playing

The full-screen player shows:

- Large album artwork
- Track title, artist, and album
- Playback group name (if using multi-room)
- **Previous**, **Play/Pause**, and **Next** buttons
- **Switch group** button to change speaker groups
- **Favorite** button (star icon, Music Assistant only)
- Volume slider

<!-- Screenshot: images/getting-started/now-playing.png -->

### Navigation

If you're connected to a Music Assistant server, bottom navigation tabs appear:

| Tab | What It Shows |
|---|---|
| **Home** | Recently played, recently added, albums, artists, playlists, radio |
| **Search** | Search your entire music collection with filters |
| **Library** | Browse albums, artists, tracks, playlists, and radio stations |
| **Playlists** | View and manage your playlists |

On tablets, navigation appears as a side rail. On Android TV, it's a navigation drawer.

See [Music Assistant Integration](Music-Assistant) for details.

## Managing Servers

You can save multiple servers and switch between them.

- Tap the **+** button on the server list to add a new server
- Each server shows its connection status: Online, Offline, Connecting, or Reconnecting
- Tap a server to connect to it
- The app remembers your servers and reconnects automatically

## Playback Controls

### Hardware Volume Buttons

Your phone's volume buttons control the server volume, staying in sync with the server and other connected players.

### Notifications and Lock Screen

When playing, a persistent notification provides playback controls (play/pause, previous, next) without opening the app. The same controls appear on your lock screen.

### Android Auto

SendSpin Player works with Android Auto. When connected to your car, you can browse your library and control playback from the car's display.

## Next Steps

- **[Music Assistant Integration](Music-Assistant)** -- Browse your library, search, and manage playlists
- **[Remote Access](Remote-Access)** -- Connect from outside your home network
- **[Settings and Features](Settings-and-Features)** -- Tune audio quality, sync, and display options
