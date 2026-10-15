# Pairing

The connection between SendSpin Player and a server is always encrypted. **Pairing** is how a server proves it is one you allowed: once paired, the server and the player recognise each other on every connection.

Whether a server asks to pair is up to the server. If yours never asks, you don't need this page.

## When You Need to Pair

You'll know a server wants to pair when:

- Now Playing shows **Pair this player** -- "*server* is waiting for a pairing token" -- with an **Open settings** button, or
- Now Playing shows **Enter this code on the server** with a six-digit code, or
- your server's own setup asks you for this player's token.

## Pairing with the Token

Every install has its own **pairing token**. To pair, you give it to the server:

1. Open **Settings**: tap **Open settings** on the notice, the gear icon on the server list, or **App Settings** in the Now Playing menu.
2. The **Pairing** section is right under the player name. It shows the token as text and as a QR code.
3. Tap **Copy pairing token**, then paste it where your server asks for it. Copy it whole, without spaces or dashes.

<p align="center"><img src="images/settings/settings-pairing-phone.png" width="300" alt="The Pairing section of Settings (token hidden)"></p>

**On a TV or another device without an easy way to paste**, scan the QR code with your phone: it copies the token to the phone, where you can paste it into your server's interface.

> **Treat the token like a password.** Anyone who has it can pair with this device. Don't post it or put it in screenshots.

## Pairing with a Code

Some servers pair by showing you a code instead. Because most servers don't support this yet, it is off by default:

1. In **Settings > Pairing**, turn on **Dynamic pairing code**.
2. Start pairing on the server. The player shows **Enter this code on the server** with a six-digit code, for example `123-456`.
3. Type the code into the server.

> Turning on Dynamic pairing code may prevent connecting to older servers. Leave it off unless your server pairs by code.

If a server asks for a code while the switch is off, the player turns it away, and the message tells you to turn on Dynamic pairing code.

After too many failed code attempts, the player stops accepting new ones and shows **Allow pairing**: "Too many recent pairing attempts." Tap **Allow pairing** on the player to try again.

## Checking the Result

After each attempt, **Settings > Pairing** shows the **Last pairing attempt**, and the main screen shows the same message briefly. The common ones:

| Message | What to do |
|---|---|
| Paired with *server*. | Nothing -- you're done |
| Pairing with *server* timed out | Start pairing again on the server |
| The code entered on *server* did not match the one shown here | Start again and enter the new code |
| *server* was turned away because this player was already pairing or connected to another server | Try again once that has finished |
| *server* asked to pair in a way this player does not accept on this connection | Pair with the token, or turn on **Dynamic pairing code** to pair with a code |
| *server* removed its pairing with this player | Pair again to use this player with that server |

**Stats for Nerds** (Now Playing menu) also shows the state of the current connection under **Encryption**: *Encrypted, paired*, *Encrypted, pairing* or *Encrypted, not paired*.

## Paired Servers

**Settings > Pairing > Paired servers** lists the servers this player is paired with.

<p align="center"><img src="images/settings/settings-display-phone.png" width="300" alt="Client ID, Paired servers and Dynamic pairing code in Settings"></p>

To unpair one, tap **Forget** and confirm. This removes the pairing **on this device only**: the server still lists the player, but won't connect until you pair again. If that server is connected now, the connection ends.

## Client ID

**Settings > Pairing > Client ID** is how servers identify this device. It is not a secret. If a server says the token does not match the client, compare this ID with the one the server shows for the player: a mismatch means the token was copied from a different device.
