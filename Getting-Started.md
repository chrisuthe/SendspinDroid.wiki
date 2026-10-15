# Getting Started

This guide walks you through installing SendSpin Player, naming it, and getting your server to play to it.

SendSpin Player is a **player**: it does not browse your music. You pick what to play in your server -- for example in Music Assistant -- and choose this device as the speaker. The app plays it in sync with your other speakers.

## Installing the App

SendSpin Player is available as an APK from GitHub. It is not on the Play Store.

1. On your Android device, open your browser and go to the [Releases page](https://github.com/chrisuthe/SendspinDroid/releases)
2. Download the latest `.apk` file
3. Open the downloaded file
4. When prompted, tap **Settings** and enable **Allow from this source**
5. Go back and tap **Install**

> You only need to allow installation from your browser once. Future updates follow the same download-and-install process.

On Android TV, install the APK the same way, using a browser or file manager app on the TV.

## First Launch

### 1. Allow notifications

On Android 13 and newer, the app first asks to send you notifications. Tap **Allow**. The notification shows that the player is waiting for a server, and holds the playback controls while music plays.

<p align="center"><img src="images/getting-started/notification-permission-phone.png" width="270" alt="Notification permission prompt"></p>

### 2. Name your player

Next, the **Welcome to SendSpin Player** dialog asks for a **Player Name**. This is the name your server shows for this device, so pick something that says where it is: "Kitchen Tablet", "Living Room TV". It starts out as the device's model name.

Type the name and tap **Continue** (or the keyboard's done key). The player does not appear on your network until you do, so no server ever sees the placeholder name. You can rename it later in **Settings**.

| Phone | Tablet |
|---|---|
| <img src="images/getting-started/welcome-phone.png" width="270" alt="Welcome dialog on a phone, renaming the player"> | <img src="images/getting-started/welcome-tablet.png" width="480" alt="Welcome dialog on a tablet"> |

**On Android TV**, the on-screen keyboard opens as soon as the dialog does, with the name selected. Either:

- Type a name and press the keyboard's **checkmark** key, which does the same as Continue, or
- Press **Back** to close the keyboard, then press **down** on the remote to move to **Continue** and press **OK**.

| Keyboard open | Keyboard closed, Continue selected |
|---|---|
| ![Welcome dialog on Android TV with the keyboard open](images/getting-started/welcome-keyboard-tv.png) | ![Welcome dialog on Android TV with Continue focused](images/getting-started/welcome-continue-tv.png) |

### 3. Wait for your server

After Continue, the player announces itself on your network and waits. The screen shows **Waiting for a server to connect**, the name it is using and the port it listens on (8928, or another one if that is taken).

<p align="center"><img src="images/getting-started/waiting-phone.png" width="270" alt="Waiting for a server to connect"></p>

You don't need to type any address. A SendSpin server on the same network -- Music Assistant included -- finds the player and connects to it by itself. The notification keeps the player listening while the app is in the background.

If the screen says **Servers cannot find this device** instead, the app could not announce itself on this network. It tries again when the network changes; meanwhile you can [search for servers](#searching-for-servers) or [add one by address](#adding-a-server-by-address).

### 4. Approve or pair it on the server

What happens when the server connects is up to the server:

- If it accepts new players, it starts using the player straight away. The player shows up in the server's list of players under the name you gave it.
- If the app shows **Waiting for approval**, the server wants you to approve the new player first. Approve it on the server.
- If the app shows **Pair this player**, the server wants this device's pairing token. Tap **Open settings**, copy the token from the **Pairing** section, and enter it on the server. See [Pairing](Pairing) for the details.

### 5. Play something

In your server, play something and choose this player as the speaker. The app switches to **Now Playing**:

![Now Playing on a tablet](images/getting-started/connected-tablet.png)

On Android TV the same screen is laid out for the big screen and the remote:

![Now Playing on Android TV](images/getting-started/connected-tv.png)

That's it -- setup is done. The rest of this page covers the Now Playing screen and the other ways to connect.

## The Now Playing Screen

While a server is connected, Now Playing is the app's only screen. It shows:

- **Album art.** Swipe it sideways for the artist photo, when the server sends one (two dots appear under the art). On TV, select the art and press **OK**.
- **Track title, artist and album**, or "Not Playing".
- **Group** -- the speaker group this player is in.
- **Progress bar.** When the server allows seeking, drag it to jump within the track. Seeking restarts the stream for the whole group.
- **Previous, Play/Pause and Next.**
- **Switch group** (the button with two arrows, under Play). Each press moves this player to the next group on the server.
- **Device Volume** -- this player's volume. The server sees the change.

The bar at the top shows the server's name, with a dot that shows the connection state. Its **menu** (three dots) holds:

| Item | What it does |
|---|---|
| **Stats for Nerds** | Live sync and connection diagnostics |
| **Edit Server** | Edit the saved server you are connected to (only for servers you added in the app) |
| **Switch Server** | Disconnect and go back to the server list |
| **App Settings** | Open [Settings](Settings-and-Features) |
| **Exit App** | Stop playback and close the app |

![The Now Playing menu](images/getting-started/menu-tablet.png)

### On Android TV

- The app appears in the TV's launcher.
- Move between the controls with the D-pad; the selected control is outlined. **Play** is selected when the screen opens.
- There is no volume slider: the remote's **volume keys** change this player's volume while a server is connected.
- The progress bar shows the position but cannot be dragged.

## Other Ways to Connect

Waiting for a server is the default, and the easiest. The app can also go looking for servers itself, or connect to an address you type. It uses one way at a time.

### Searching for Servers

On the server list, tap **Search for servers instead**. The app stops announcing itself and lists the SendSpin servers it finds on the network; tap **Quick Connect** on one to connect to it.

<p align="center"><img src="images/getting-started/searching-phone.png" width="270" alt="Searching for servers"></p>

Tap **Wait for a server to connect instead** to go back to the default.

> While searching, the player is not announced, so servers cannot find it. Use this mode only if your server does not connect to players by itself.

### Adding a Server by Address

If your server is on your network but neither side finds the other (some routers block discovery between network segments), add it by address. Tap **Add Your First Server** (or the **+** button once you have saved servers):

1. **Find Your Server** -- pick a discovered server, or type the address under **Or enter manually**, for example `192.168.1.100:8927`. Tap **Next**.
2. **Testing Connection** -- the app connects to the server to check it. If the test fails, you return to the first step: check the address and that the server is running.
3. **Save Server** -- give the server a **Server Name** ("Home", "Living Room"), optionally tick **Set as default**, and tap **Save**.

<p align="center"><img src="images/getting-started/add-server-phone.png" width="270" alt="Find Your Server, the first step of Add Server"></p>

Saved servers appear in the server list in both modes. Tap one to connect. While you are connected to a saved server, the player stops announcing itself.

### Managing Saved Servers

**Long-press** a server in the list for:

- **Edit Server**
- **Set as default** / **Remove default** -- the default server is marked with a star. In search mode the app connects to it automatically when it finds it.
- **Delete Server**

## Playback Controls Outside the App

### Notification and Lock Screen

While connected, the media notification and the lock screen show the track and the **Play/Pause**, **Previous** and **Next** buttons, plus a seek bar. Each control appears only when the server supports it.

### Hardware Volume Buttons

On phones and tablets, the volume buttons change the device's media volume, and the app reports it to the server as this player's volume. The **Device Volume** slider follows.

### Android Auto

In Android Auto, SendSpin Player shows a **Connect** list with your saved servers (and, in search mode, the servers it finds). Pick one to connect, then control playback from the car's display. There is no music library or voice search in Android Auto: choose what to play in your server.

## Next Steps

- **[Pairing](Pairing)** -- Pair the player with a server that asks for it
- **[Music Assistant](Music-Assistant)** -- Use the player with Music Assistant
- **[Remote Access](Remote-Access)** -- Network requirements, and listening away from home
- **[Settings and Features](Settings-and-Features)** -- Rename the player, tune sync and audio, and more
