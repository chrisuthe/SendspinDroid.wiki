# Remote Access

SendSpin Player can connect to your server from anywhere -- not just your home WiFi network. There are three ways to do this.

## Which Method Should I Use?

| Method | Best For | Requires |
|---|---|---|
| **Remote ID** | Simplest setup, works from anywhere | Music Assistant with Remote Access enabled |
| **Reverse Proxy** | Full control, works with any server | A reverse proxy (e.g., Nginx, Caddy) in front of your server |
| **VPN** | Secure access to your whole network | A VPN server at home (e.g., WireGuard, Tailscale) |

> With a VPN, you don't need to configure anything special in the app -- just connect to your VPN and use the local connection as if you were home.

## Remote ID (Music Assistant)

If your server runs Music Assistant with Remote Access enabled, this is the easiest option.

### What You Need

- A Music Assistant server with Remote Access turned on
- Your 26-character Remote ID (found in the Music Assistant settings)

### Setting It Up

During the **Add Server** wizard:

1. Complete the local connection and Music Assistant login steps
2. On the **Remote Access** step, choose **Remote Access ID**
3. Enter your Remote ID, or tap the **QR code** button to scan it

<!-- Screenshot: images/remote-access/remote-id-entry.png -->

### Scanning a QR Code

If you have a QR code for your Remote ID (for example, displayed in Music Assistant's settings):

1. Tap the **QR code scan** button
2. Point your phone's camera at the QR code
3. The Remote ID fills in automatically

> **Tip:** You can also display the QR code on another screen (computer, tablet) and scan it with your phone.

### How It Works

Remote ID uses WebRTC to create a direct connection between your phone and your server, even across the internet. The connection is encrypted and routed through Music Assistant's relay infrastructure.

When you're on your home WiFi, the app connects directly to your server (faster, lower latency). When you're away, it automatically switches to the Remote ID connection.

## Reverse Proxy

A reverse proxy sits in front of your server and makes it accessible via a public URL. This gives you full control over authentication and encryption.

### What You Need

- A reverse proxy (Nginx, Caddy, etc.) exposing your SendSpin server
- A domain name or public IP
- TLS certificate (strongly recommended)

### Setting It Up

During the **Add Server** wizard:

1. Complete the local connection steps
2. On the **Remote Access** step, choose **Reverse Proxy**
3. Enter your proxy URL, for example: `https://music.example.com/sendspin`
4. Choose your authentication method:
   - **Username & Password** -- enter your credentials
   - **Token** -- paste a pre-generated authentication token

<!-- Screenshot: images/remote-access/proxy-setup.png -->

### Authentication

The app sends your credentials as a Bearer token in the WebSocket upgrade request. Your reverse proxy should validate this token and forward the connection to your SendSpin server.

**Login mode:** The app logs in with username/password to obtain a token, then uses that token for subsequent connections.

**Token mode:** You provide a pre-generated token directly. Useful if your proxy uses API keys or if you've obtained a token through another method.

## Connection Priority

The app automatically chooses the best connection method based on your current network:

| Network | Connection Order |
|---|---|
| **WiFi / Ethernet** | Local first, then Proxy, then Remote ID |
| **Cellular** | Proxy first, then Remote ID (skips local) |
| **VPN** | Proxy first, then Remote ID, then Local |

When you switch networks (for example, leaving home and switching to cellular), the app automatically reconnects using the best available method. You don't need to do anything -- it just keeps playing.

## Automatic Reconnection

If your connection drops (network change, server restart, etc.), the app automatically tries to reconnect:

- It cycles through your configured connection methods
- A banner at the top of the screen shows the reconnection status
- Playback resumes automatically once reconnected

## Troubleshooting

### Remote ID says "Connection failed"

- Verify Remote Access is enabled in your Music Assistant settings
- Check that the Remote ID is correct (26 characters, all uppercase)
- Make sure your server has internet access for the WebRTC relay

### Proxy says "Connection refused"

- Verify your proxy URL is correct and accessible from your browser
- Check that TLS certificates are valid (expired certs will fail)
- Confirm your authentication credentials are correct

### Connection keeps dropping

- On cellular, check your data connection is stable
- If using a proxy, check your proxy server's logs for errors
- Try switching between connection methods to isolate the issue

### Audio quality over remote connections

- Remote connections may have higher latency than local WiFi
- Consider using **Opus** codec for remote connections (smaller bandwidth, good quality)
- FLAC is best reserved for local WiFi where bandwidth is plentiful
- See [Settings and Features](Settings-and-Features) for codec configuration
