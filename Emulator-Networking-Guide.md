# Emulator Networking Guide

A technical reference for how Android emulator networking works and how it affects SendspinDroid testing.

For the step-by-step setup guide, see [Android Emulator Setup](Android-Emulator-Setup).

---

## How Emulator Networking Works

Each Android emulator instance runs behind a virtual router with NAT (Network Address Translation). The emulator can reach the internet and your host machine, but the network behaves differently from a real WiFi connection.

```
                    ┌──────────────────────────────┐
                    │     Host Machine              │
                    │                               │
Internet ──────────►│  SendSpin Server :8927        │
                    │  Music Assistant :8095        │
                    │                               │
                    │    10.0.2.2 (from emulator)   │
                    │         │                     │
                    │    ┌────┴─────────────────┐   │
                    │    │  Virtual Router       │   │
                    │    │  10.0.2.1 (gateway)   │   │
                    │    └────┬─────────────────┘   │
                    │         │                     │
                    │    ┌────┴─────────────────┐   │
                    │    │  Android Emulator     │   │
                    │    │  10.0.2.15            │   │
                    │    │                       │   │
                    │    │  SendspinDroid App    │   │
                    │    └──────────────────────┘   │
                    └──────────────────────────────┘
```

## Special IP Addresses

| Address | What It Is |
|---|---|
| `10.0.2.1` | Virtual router / gateway |
| `10.0.2.2` | **Host machine loopback** (alias for host's `127.0.0.1`) |
| `10.0.2.3` | First DNS server |
| `10.0.2.15` | The emulator itself |

The critical one for SendspinDroid: **`10.0.2.2`** reaches your host machine.

## Why mDNS Discovery Fails

SendspinDroid discovers servers by sending mDNS queries for `_sendspin-server._tcp.` on the local network. This requires:

1. **Multicast UDP** packets sent to `224.0.0.251` on port `5353`
2. All devices on the **same broadcast domain**
3. A **multicast lock** on the WiFi interface

The emulator fails all three requirements:

- The virtual router **does not forward multicast** packets
- The emulator is on an **isolated virtual subnet** (`10.0.2.0/24`), not your real LAN
- The emulator has **no real WiFi interface**, so multicast lock acquisition is meaningless

**Result:** The app's `NsdDiscoveryManager` will search and find nothing. This is a platform limitation, not a bug.

**Workaround:** Always use manual server entry on emulators.

---

## Connection Scenarios

### Scenario 1: Server on Host Machine (Most Common)

Your SendSpin server runs on `localhost:8927` on your development machine.

**App configuration:**
- Address: `10.0.2.2:8927`

**What happens:**
1. App opens WebSocket to `ws://10.0.2.2:8927/sendspin`
2. Emulator's virtual router translates `10.0.2.2` to host's `127.0.0.1`
3. Connection reaches server on host

### Scenario 2: Server on Another Machine on LAN

Your server runs on `192.168.1.50:8927` (a different computer on your network).

**App configuration:**
- Address: `192.168.1.50:8927`

**What happens:**
1. App opens WebSocket to `ws://192.168.1.50:8927/sendspin`
2. Virtual router NATs the connection through the host machine's network stack
3. Connection reaches the other machine via your real network

No special IP translation needed -- use the server's real LAN IP.

### Scenario 3: Remote Access via WebRTC

Your server is accessible via a Music Assistant Remote ID.

**App configuration:**
- Remote ID: enter or scan QR code

**What happens:**
1. App connects to Music Assistant signaling server over the internet
2. WebRTC connection is established through ICE/STUN/TURN
3. Audio streams over the WebRTC DataChannel

This works normally on emulators because it uses internet routing, not local multicast.

### Scenario 4: Proxy / Reverse Proxy

Your server is behind an HTTPS reverse proxy at `https://ma.example.com/sendspin`.

**App configuration:**
- Proxy URL: `https://ma.example.com/sendspin`
- Authentication credentials if required

Works normally on emulators -- standard HTTPS over the internet.

---

## Firewall Considerations

Windows Firewall can block connections from the emulator to your host machine's server.

### Symptoms
- Manual entry with `10.0.2.2:8927` gives "Connection refused" or timeout
- Server is confirmed running and accessible from host browser

### Fix: Add Inbound Rule

1. Open **Windows Security > Firewall & network protection > Advanced settings**
2. Click **Inbound Rules > New Rule**
3. Select **Port** > **TCP** > Specific port: `8927`
4. **Allow the connection**
5. Apply to all profiles (Domain, Private, Public)
6. Name it "SendSpin Server"

If you also use Music Assistant, add port `8095` the same way.

### Quick Test

From a PowerShell prompt on the host, verify the server is listening:
```powershell
Test-NetConnection -ComputerName localhost -Port 8927
```

---

## Port Forwarding with ADB

In some setups, you may want to forward a port from the emulator to the host:

```bash
# Forward emulator port 8927 to host port 8927
adb forward tcp:8927 tcp:8927
```

This is usually **not needed** for SendspinDroid (the `10.0.2.2` approach is simpler), but can be useful for debugging or if you have a non-standard setup.

### Reverse Port Forwarding

Forward a host port into the emulator:
```bash
# Make host port 8927 accessible as localhost:8927 inside the emulator
adb reverse tcp:8927 tcp:8927
```

With reverse forwarding, the app could connect to `localhost:8927` instead of `10.0.2.2:8927`. This is an alternative approach if `10.0.2.2` causes issues.

---

## Network Simulation

### Latency and Speed

Test how the app handles poor network conditions:

```bash
# Add 100ms latency
emulator -avd YOUR_AVD_NAME -netdelay 100

# Simulate EDGE (2G) speeds
emulator -avd YOUR_AVD_NAME -netspeed edge

# Simulate UMTS (3G) speeds
emulator -avd YOUR_AVD_NAME -netspeed umts
```

Available speed presets: `gsm`, `hscsd`, `gprs`, `edge`, `umts`, `hsdpa`, `lte`, `evdo`, `full`

Available delay presets: `gprs` (150-550ms), `edge` (80-400ms), `umts` (35-200ms), `none` (0ms)

### What to Test Under Poor Conditions

- **Auto-reconnect:** Does the app reconnect after a dropped connection?
- **Buffering:** Does audio buffer correctly with high latency?
- **Codec selection:** Does the app prefer Opus over FLAC on slow connections?
- **UI responsiveness:** Does the library/search UI remain usable?

---

## Multiple Emulators

### Running Several Emulators at Once

Each running emulator gets a unique ADB port:

| Emulator | Console Port | ADB Port |
|---|---|---|
| First | 5554 | 5555 |
| Second | 5556 | 5557 |
| Third | 5558 | 5559 |

Target a specific emulator with ADB:
```bash
adb -s emulator-5554 install app-debug.apk
adb -s emulator-5556 install app-debug.apk
```

### Multi-Room Sync Testing

1. Launch 2-3 emulators
2. Install SendspinDroid on each
3. Connect each to the same server at `10.0.2.2:8927`
4. Each emulator registers as a separate player
5. Group them together on the server
6. Observe synchronized playback (UI only -- audio sync won't be accurate on emulators)

> **Important:** Emulator audio output goes through the host system's audio mixer. The timing of audio playback between multiple emulators is not representative of real device sync. Use physical devices for audio synchronization testing.

---

## Debugging Network Issues

### Check Emulator Connectivity

From the emulator's terminal (or via ADB shell):
```bash
adb shell ping -c 3 10.0.2.2
```

If this times out, the virtual network is misconfigured.

### Monitor WebSocket Traffic

**Option 1: Server-side logs**
Enable debug logging on your SendSpin server to see connection attempts and messages.

**Option 2: Android Studio Network Inspector**
- **View > Tool Windows > App Inspection**
- Select the running app instance
- Switch to Network Inspector tab
- Shows HTTP/WebSocket connection establishment (limited message-level detail for WebSocket)

**Option 3: App debug logs**
- In SendspinDroid: Settings > Debug Logging > Enable
- Reproduce the issue
- Settings > Debug Logging > Share Logs
- Logs include connection attempts, errors, and protocol messages

### Common Network Errors in Logcat

Filter Logcat by `com.sendspindroid` and look for:

| Error | Likely Cause |
|---|---|
| `java.net.ConnectException: Connection refused` | Server not running, wrong port, or firewall blocking |
| `java.net.SocketTimeoutException` | Server unreachable, wrong IP, or network latency |
| `java.net.UnknownHostException` | DNS resolution failure (shouldn't happen with IP addresses) |
| `javax.net.ssl.SSLHandshakeException` | TLS certificate issue (proxy connections) |
| `WebSocket connection failed` | Server rejected the WebSocket upgrade |
