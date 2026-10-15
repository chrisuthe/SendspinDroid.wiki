# Music Assistant

[Music Assistant](https://music-assistant.io/) is a SendSpin server, so SendSpin Player works as one of its speakers: Music Assistant finds the player on your network, lists it with your other players, and streams to it in sync with them.

## Requirements

- **Music Assistant 2.11 or newer.** The player only makes encrypted connections, which older versions don't support. With an older server, the app reports that the server does not support encrypted connections.
- The Android device on the **same network** as Music Assistant. See [Remote Access](Remote-Access) for the details.

## Adding the Player

1. Install the app and give the player a name in the welcome dialog -- see [Getting Started](Getting-Started).
2. Leave it on **Waiting for a server to connect** (the default). Music Assistant finds it and connects by itself.
3. If the app shows **Waiting for approval** or **Pair this player**, approve or pair it on the server -- see [Pairing](Pairing).

The player then appears among Music Assistant's players, under the name you gave it.

## Playing Music

Choose what to play in **Music Assistant's own interface** -- its web interface or app -- and pick this player as the speaker. Browsing, search, the queue, playlists and favorites all live there.

The SendSpin Player app shows what is playing and gives you the controls for it:

- Album art (swipe it for the artist photo), title, artist and album
- **Previous**, **Play/Pause** and **Next**
- The progress bar, which you can drag to seek when Music Assistant allows it (on phones and tablets)
- **Device Volume** -- Music Assistant sees the change
- **Switch group**

> Earlier versions of SendSpin Player had a built-in library browser. It has been removed: the app is a player, and Music Assistant's interface does the browsing.

## Speaker Groups

Groups are set up in Music Assistant. The Now Playing screen shows the player's current group under the track (**Group:** ...).

The **Switch group** button (two arrows) asks Music Assistant to move this player to the next group. Each press moves it one group on; there is no list to pick from.

## Renaming the Player

Change the name in **Settings > Player Name**. The player reconnects under the new name, and Music Assistant shows it right away.

## Sync Offset

If this player plays slightly ahead of or behind the others, adjust **Manual Sync Offset** in **Settings > Audio Sync** (see [Settings and Features](Settings-and-Features#manual-sync-offset)).

Music Assistant can also set an offset for the player. When it does, its value is used for the rest of the connection, unless you change the offset in the app.

## Troubleshooting

### The player doesn't appear in Music Assistant

- Check the app's server list says **Waiting for a server to connect** and shows **Listening on port** *number*. If it says **Servers cannot find this device**, the app could not announce itself on this network.
- Make sure the device and Music Assistant are on the same network. Guest networks, VLANs and "client isolation" settings can stop them from finding each other -- see [Remote Access](Remote-Access#network-requirements).
- As a workaround, connect from the app instead: [add the server by address](Getting-Started#adding-a-server-by-address), using Music Assistant's address and SendSpin port (for example `192.168.1.100:8927`).

### "This server does not support encrypted connections"

Update Music Assistant to 2.11 or newer.

### The app says "Waiting for approval" or "Pair this player"

Music Assistant wants you to approve or pair the player before it uses it. See [Pairing](Pairing).
