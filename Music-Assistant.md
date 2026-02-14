# Music Assistant Integration

When connected to a [Music Assistant](https://music-assistant.io/) server, SendSpin Player becomes a full music browser and controller. You can search your library, manage playlists, control playback queues, and more.

> If your server is not running Music Assistant, the app still works for synchronized audio playback -- you just won't have the library browsing features described here.

## Home Tab

The Home tab shows your music at a glance with horizontal carousels:

- **Recently Played** -- Pick up where you left off
- **Recently Added** -- New music in your library
- **Albums**, **Artists**, **Playlists**, **Radio Stations** -- Quick access to your collection

Tap any item to start playing it or view its details.

<!-- Screenshot: images/music-assistant/home-tab.png -->

## Search

Tap the **Search** tab to find anything in your library.

- Type in the search bar at the top
- Use **filter chips** to narrow results: Albums, Artists, Tracks, Playlists, or Radio
- Results are grouped by category with section headers
- Tap a result to play it or view details

<!-- Screenshot: images/music-assistant/search.png -->

## Library

The **Library** tab lets you browse your full collection. Swipe between sub-tabs:

| Sub-Tab | Contents |
|---|---|
| **Albums** | All albums with cover art |
| **Artists** | All artists |
| **Tracks** | Individual songs |
| **Playlists** | Your playlists |
| **Radio** | Internet radio stations |

Each sub-tab supports sorting and has an overflow menu on each item for quick actions.

### Quick Actions

Tap the three-dot menu on any album, track, artist, or playlist for:

- **Play** -- Start playing immediately
- **Play Next** -- Insert after the current track
- **Add to Queue** -- Append to the end of the queue
- **Add to Playlist** -- Save to an existing or new playlist

You can also **long press** an item to access these actions.

<!-- Screenshot: images/music-assistant/library-albums.png -->

## Album and Artist Detail Screens

Tap an album or artist to see its detail screen:

- **Album detail** -- Cover art, track listing, and action buttons (Play, Shuffle, Add to Playlist)
- **Artist detail** -- Artist image, discography, and top tracks

Tap any track in the list to start playing from that point. Use the overflow menu on individual tracks for Play Next, Add to Queue, etc.

<!-- Screenshot: images/music-assistant/album-detail.png -->

## Playlists

The **Playlists** tab shows all your playlists.

### Creating a Playlist

Tap the **+** floating action button to create a new playlist. Give it a name and it's ready to use.

### Adding Tracks to a Playlist

From anywhere in the app -- library, search results, album detail -- tap the overflow menu on a track and choose **Add to Playlist**, then select which playlist.

### Managing a Playlist

Tap a playlist to view its contents. From here you can:

- Tap a track to start playing from that point
- Remove individual tracks
- Play or shuffle the entire playlist

<!-- Screenshot: images/music-assistant/playlists.png -->

## Queue Management

The queue shows what's playing now and what's coming up next.

### Viewing the Queue

- On phones, the queue appears as a bottom sheet from the Now Playing screen
- On tablets (landscape), the queue can appear as a side panel

### Queue Actions

- See the **current track** highlighted at the top
- View all **upcoming tracks**
- **Remove** a track by swiping or using the overflow menu
- If the queue is empty, a **Browse Library** button takes you back to the Library tab

<!-- Screenshot: images/music-assistant/queue.png -->

## Playback Controls

When connected to Music Assistant, you get full playback control:

| Control | What It Does |
|---|---|
| **Play / Pause** | Start or pause playback |
| **Previous** | Go to the previous track |
| **Next** | Skip to the next track |
| **Shuffle** | Randomize the play order |
| **Repeat** | Repeat the current track or queue |
| **Volume** | Adjust volume with the slider or hardware buttons |
| **Favorite** | Star a track to mark it as a favorite |
| **Switch Group** | Change which speaker group you're listening on |

These controls are available on the Now Playing screen, in the mini player, on the lock screen notification, and through Android Auto.

## Multi-Room Playback

If you have multiple players connected to the same SendSpin server:

1. Tap the **Switch Group** button on the Now Playing screen
2. Select which group of speakers to play through
3. All speakers in the group play in perfect sync

Each device running SendSpin Player appears as its own player on the server. Group management is handled on the server side.
