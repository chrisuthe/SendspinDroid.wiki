# Remote Access

SendSpin Player connects to your server **on your local network only**. The Remote ID (WebRTC) and reverse proxy connection methods of earlier versions have been removed.

## Network Requirements

- The device and the server on the **same network**, over WiFi or Ethernet.
- The player and the server find each other with **mDNS** (also called Zeroconf or Bonjour):
  - By default, the player announces itself as `_sendspin._tcp` and listens on port **8928** (or another port if that one is taken; the server list shows the one in use). The server connects to it.
  - In search mode, the player looks for servers announcing `_sendspin-server._tcp`, and connects to the one you tap.

mDNS does not cross between network segments by default. If your network separates devices -- a guest network, VLANs, or WiFi "client isolation" -- either:

- enable an mDNS repeater or reflector on your router, so the two can find each other, or
- [add the server by address](Getting-Started#adding-a-server-by-address) in the app. A typed address needs the port too, for example `192.168.1.100:8927`.

## Listening Away from Home

There is no built-in way to connect from outside your network. To listen away from home, bring the device onto your home network with a **VPN** (for example WireGuard or Tailscale):

1. Connect the device to your VPN.
2. Discovery does not work over most VPNs, so [add the server by address](Getting-Started#adding-a-server-by-address), using the server's home network address and port.

Exposing your server's SendSpin port to the internet is not supported.

## Automatic Reconnection

If the connection drops -- the network changes, the server restarts -- the player recovers by itself. How depends on which side connected:

- **The server connected to the player** (the default): the player goes back to waiting, and the server reconnects when it can.
- **The player connected to the server** (search mode, or a saved server): the player retries after 0.5 seconds, then 1, 2, 4, 8, 15 and 30 seconds, then every 60 seconds, with no limit. It retries straight away when the network comes back or the server reappears.

While the player retries, the top bar shows **Reconnecting...** with an amber dot, and a banner shows **Reconnecting to** *server* **(attempt** *N***)**. The notification says the same. Playback resumes when the connection is back. **Switch Server** or **Exit App** stops the retries.

## Troubleshooting

### The server can't find the player

See [Network Requirements](#network-requirements) above, and [Music Assistant troubleshooting](Music-Assistant#troubleshooting) if your server is Music Assistant.

### The connection keeps dropping

- On a device that is always on, such as a wall tablet or a TV, turn on **High Power Mode** in **Settings > Performance**. It keeps WiFi and the CPU awake while connected.
- With High Power Mode on, tap the **battery optimization** row below it to exempt the app from Android's battery optimization.
- Check the **Network** section of **Stats for Nerds** for a weak WiFi signal.

### "This server does not support encrypted connections"

The server is too old. SendSpin Player needs a server that speaks SendSpin 1.0, such as Music Assistant 2.11 or newer.
