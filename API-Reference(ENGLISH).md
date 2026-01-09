# ESP_NowAdhoc Library API Manual

Last updated: 2025-12-19

Note:
- This document is an API manual based on the repository description (group settings, role settings, security, automatic peering by broadcast, peer monitoring by heartbeat). Actual function names, class names, and signatures should be confirmed against the repository's headers (.h) and sources (.cpp). If you want an exact API reference, I can read the source files and generate the documentation from the real code.

This manual contains:
- Library overview
- Requirements & installation
- Quick start (get running fast)
- API reference (classes, functions, callbacks)
- Examples (send/receive, broadcast, automatic peering, heartbeat)
- Troubleshooting & FAQ

---

## 1. Library Overview

The ESP_NowAdhoc library provides utilities to build an ad-hoc network using ESP-NOW on ESP32 with minimal effort. Key features:

- Group (network) configuration: devices using the same group ID communicate together
- Role configuration: manage device roles such as "controller" or "member"
- Security settings: pre-shared key (PSK) support where applicable
- Automatic peering: peer discovery and registration via broadcast
- Peer monitoring: heartbeat-based peer liveness tracking
- Event-driven receive and peer-state callbacks

---

## 2. Requirements & Installation

Required environment:
- ESP32 board (Arduino-ESP32 core installed)
- Arduino IDE or PlatformIO
- This library (ESP_NowAdhoc)

Typical installation:
1. Clone from GitHub:
   - git clone https://github.com/hinyhiny/ESP_NowAdhoc.git
2. Add to Arduino IDE:
   - Sketch -> Include Library -> Add .ZIP Library (if using ZIP)
   - Or place the repository in your Arduino libraries folder

PlatformIO:
- Add the GitHub URL or local path to lib_deps to install

---

## 3. Quick Start

Minimal example to get running (conceptual — adjust actual header/class names to match the library):

```cpp
#include <Arduino.h>
#include <ESPNowAdhoc.h> // Adjust to the actual header name

ESPNowAdhoc adhoc;

void onReceive(const uint8_t *mac, const uint8_t *data, size_t len) {
  Serial.printf("Received %u bytes from %02x:%02x:%02x:%02x:%02x:%02x\n",
                (unsigned)len, mac[0],mac[1],mac[2],mac[3],mac[4],mac[5]);
  // Process data
}

void setup() {
  Serial.begin(115200);
  adhoc.begin();                        // Initialize ESP-NOW
  adhoc.setGroupId("my-group");         // Set group
  adhoc.setRole("member");              // Set role
  adhoc.enableAutoPeer(true);           // Enable automatic peering
  adhoc.onReceive(onReceive);           // Register receive callback
  adhoc.startHeartbeat(5000);           // Send heartbeat every 5 seconds
}

void loop() {
  // If adhoc.loop() exists, call it here
  // If adhoc handles internals itself, an empty loop is fine
  delay(1000);
}
```

---

## 4. API Reference (Assumed)

Below is a suggested API layout. Confirm actual names and signatures in the source.

Class: ESPNowAdhoc

- Constructors / Destructor
  - ESPNowAdhoc()
  - ~ESPNowAdhoc()

- Initialization / Shutdown
  - bool begin(uint8_t wifiMode = WIFI_STA)
    - Description: Configure WiFi mode and initialize ESP-NOW.
    - Parameters: wifiMode — WiFi mode (e.g., WIFI_STA, WIFI_AP)
    - Returns: true on success
  - void end()
    - Description: Shutdown ESP-NOW and free resources

- Group / Network Configuration
  - void setGroupId(const char* groupId)
    - Description: Set the group ID. Devices in the same group are treated as part of the same network (application-level filtering).
  - String getGroupId()

- Role Configuration
  - void setRole(const char* roleName)
  - String getRole()

- Security
  - bool setPresharedKey(const uint8_t *psk, size_t len)
    - Description: Set a PSK (pre-shared key). Used for message protection if the library supports it.
    - Returns: true on successful setting

- Peer Management
  - bool addPeer(const uint8_t mac[6], uint8_t channel = 0)
    - Description: Register a peer with the specified MAC address
  - bool removePeer(const uint8_t mac[6])
  - size_t getPeerCount()
  - std::vector<PeerInfo> getPeers()
    - PeerInfo might be { uint8_t mac[6]; String role; unsigned long lastSeen; bool connected; }

- Automatic Peering (Broadcast-based Discovery)
  - void enableAutoPeer(bool enable)
  - bool isAutoPeerEnabled()

- Sending
  - bool send(const uint8_t mac[6], const uint8_t *data, size_t len, bool requireAck = true)
    - Description: Send data to a specific peer (MAC). Broadcast address may be used for group broadcast.
    - Returns: true if queued successfully
  - bool broadcast(const uint8_t *data, size_t len)
    - Description: Broadcast to the group

- Receive Events
  - typedef void (*ReceiveCallback)(const uint8_t *mac, const uint8_t *data, size_t len);
  - void onReceive(ReceiveCallback cb)

- Peer State Events
  - typedef void (*PeerEventCallback)(const uint8_t *mac, bool joined);
  - void onPeerEvent(PeerEventCallback cb)
    - joined = true -> peer joined/detected
    - joined = false -> peer left/timed out

- Heartbeat
  - void startHeartbeat(unsigned long intervalMs)
    - Description: Send periodic heartbeats and use received heartbeats to judge peer liveness
  - void stopHeartbeat()
  - void onHeartbeatReceived(ReceiveCallback cb) or void onPeerHeartbeat(const uint8_t *mac, unsigned long timestamp)

- Settings (optional)
  - void setChannel(uint8_t channel)
  - uint8_t getChannel()
  - void setRetry(uint8_t retries)
  - void setTimeout(unsigned long ms)
  - void setDebug(bool enabled)

- Utilities
  - String macToString(const uint8_t mac[6])
  - bool parseMac(const String &s, uint8_t mac[6])

Return values / error handling:
- Many functions return bool to indicate success/failure. An enum of error codes (e.g., AdhocError) may be provided by the library in a fuller implementation.

---

## 5. Callback Signatures (Examples)

Receive callback:
```cpp
void onReceive(const uint8_t *mac, const uint8_t *data, size_t len);
```

Peer event:
```cpp
void onPeerEvent(const uint8_t *mac, bool joined);
// joined == true: peer joined
// joined == false: peer left / timed out
```

Heartbeat:
```cpp
void onHeartbeat(const uint8_t *mac, unsigned long lastSeenTimestamp);
```

---

## 6. Usage Examples (Detailed)

1) Automatically discover peers and exchange text messages

```cpp
#include <Arduino.h>
#include <ESPNowAdhoc.h>

ESPNowAdhoc adhoc;

void onReceive(const uint8_t *mac, const uint8_t *data, size_t len) {
  String s((const char*)data, len);
  Serial.printf("From %s: %s\n", adhoc.macToString(mac).c_str(), s.c_str());
}

void onPeer(const uint8_t *mac, bool joined) {
  Serial.printf("Peer %s: %s\n", adhoc.macToString(mac).c_str(), joined ? "joined" : "left");
}

void setup() {
  Serial.begin(115200);
  adhoc.begin();
  adhoc.setGroupId("office-lights");
  adhoc.setRole("switch");
  adhoc.onReceive(onReceive);
  adhoc.onPeerEvent(onPeer);
  adhoc.enableAutoPeer(true);
  adhoc.startHeartbeat(3000);
}

void loop() {
  // Broadcast a message every 2 seconds
  static unsigned long last = 0;
  if (millis() - last > 2000) {
    last = millis();
    const char *msg = "ping";
    adhoc.broadcast((const uint8_t*)msg, strlen(msg));
  }
}
```

2) Send data to a specific peer

```cpp
uint8_t peerMac[6] = {0x24,0x6F,0x28,0xAA,0xBB,0xCC};
const uint8_t payload[] = {0x01, 0x02, 0x03};

if (!adhoc.send(peerMac, payload, sizeof(payload))) {
  Serial.println("send failed");
}
```

---

## 7. Heartbeat and Peer Lifecycle

- When heartbeat is enabled, nodes periodically transmit heartbeat packets.
- The library records the last-received timestamp for each peer and marks peers as dead if not heard from for a threshold (e.g., 3× interval), emitting a leave/timeout event.
- Heartbeat payloads can include basic status info (role, battery, RSSI, etc.) depending on implementation.

Recommended parameters:
- Heartbeat interval: 2–10 seconds (tune for your use)
- Timeout threshold: 2–4× the heartbeat interval

---

## 8. Design Notes for Broadcast / Auto-Peering

- ESP-NOW broadcast range and behavior are limited; ensure all devices operate on the same channel.
- WiFi mode (AP vs STA) may affect behavior due to ESP32 WiFi stack limitations.
- When many devices simultaneously broadcast for discovery, collisions and retries increase; include random jitter in broadcasts to reduce contention.
- If enabling security, be careful with key distribution—shipping PSKs in plaintext is insecure. Consider a secure provisioning process.

---

## 9. Troubleshooting

- No messages received
  - Verify same channel and same group ID
  - Check for WiFi mode conflicts (AP vs STA)
  - Confirm MAC byte order (display vs internal representation)

- Peers frequently disconnect
  - Increase heartbeat interval or relax timeout
  - Check RF environment (RSSI, interference)

- Encryption/PSK not working
  - Verify compatibility with ESP-NOW native encryption if used
  - If encryption is implemented at the application layer, verify key sharing/provisioning method

---

## 10. FAQ

Q: Can I use ESP-NOW and WiFi STA/AP simultaneously?
- In many cases yes, but there are constraints related to the ESP32 WiFi stack. Running on a fixed, same channel is recommended.

Q: Is this library compatible with ESP8266?
- Most ESP-NOW libraries target ESP32. ESP8266 supports a similar protocol but APIs and behavior differ; confirm compatibility.

Q: Can this scale to dozens or hundreds of nodes?
- Simple broadcast-based discovery and peering does not scale well. For many nodes, partitioning, rate-limiting, and enhanced message control are necessary.

---

## 11. Developer Tips (What to check in the implementation)

- Inspect public API in the header files (*.h) first.
- Check peer storage structures, max peer count, and memory usage.
- Determine whether callbacks are invoked from an ISR context (avoid heap allocation and Serial I/O if so).
- Verify retry policy and failure/callback behavior for sends.

---
