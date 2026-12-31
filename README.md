<p align="center">
  <img src="RRDeskLOGO.png" alt="RR Desk Logo" width="120" />
</p>

<h1 align="center">RR Desk — Rust Remote Desk <code>v1.0.2</code></h1>

<p align="center">
  <b>Fast. Lightweight. Encrypted. Zero Setup.</b><br/>
  Standalone <b>Windows ↔ Linux</b> remote desktop built in Rust — share a 9-digit Desk ID and connect anywhere.
</p>

---

## Downloads (`v1.0.2`)

| Platform | File | Notes |
| --- | --- | --- |
| **Windows (x64)** | [`RR-Desk.exe`](https://github.com/HanuGupta-06/RR-Desk-Public/releases) | Standalone executable (no install needed) |
| **Linux (x64)** | [`RR-Desk`]([./RR-Desk](https://github.com/HanuGupta-06/RR-Desk-Public/releases)) | Standalone binary (no install needed) |

---

## Key Benefits

### 1. Works on Both LAN & WAN (Any Internet / Network)
- **Same Wi-Fi / LAN:** Connects directly over your local network with **0 internet data** and ultra-fast speed.
- **Different Networks (WAN — Jio, Airtel, Mobile Hotspots, Home Routers):** Works smoothly even when both PCs are on completely different networks (for example, one PC on **Jio** and the other on **Airtel**). No port forwarding, no IP address typing, and no extra setup required.
- **Smart Auto-Connect:** Automatically picks the fastest available path for your network — local LAN first, direct connection next, and encrypted internet routing when routers block direct links.

### 2. Full Owner Permission & Safety
- **Ask Before Connecting:** Nobody can view or control your PC without your approval. Every incoming connection requires the owner to click **Accept** or **Decline**.
- **Waiting for Owner Approval:** If a remote connection needs approval or the owner isn't ready yet, RR Desk shows a clean *"Waiting for Owner Approval"* screen and connects automatically the moment it is approved.
- **End-to-End Encrypted:** All screen frames, mouse/keyboard controls, clipboard data, and transferred files are encrypted with **TLS 1.3 (QUIC over UDP)**.
- **Instant Control Toggle:** Press `F9` anytime to turn remote mouse/keyboard control ON or OFF.

### 3. Smooth, Low-Data & Built-In Tools
- **One File, Zero Clutter:** No separate installers or complicated settings.
- **Low Bandwidth, Crisp Text:** Smart hybrid compression keeps text sharp while saving mobile data.
- **Built-In Productivity:** Background clipboard sync (text & files), multi-file transfer with live progress & speed, fullscreen mode (`F11`), and Recent Sessions cards.

---

## How to Use (Simple Steps)

### Step 1: Open RR Desk on Both PCs
- **Windows:** Double-click **`RR-Desk.exe`** (click **Yes** on the Administrator prompt).
- **Linux (Ubuntu / Fedora / Debian / Zorin / Arch):**
  ```bash
  chmod +x RR-Desk
  ./RR-Desk
  ```
  *(Tip: For best speed on Ubuntu GNOME, select **Ubuntu on Xorg** on the login screen.)*

### Step 2: Share the 9-Digit Desk ID
- Each PC automatically gets its own unique **9-digit Desk ID** on the home screen.
- Copy and share that ID with the person you want to connect.

### Step 3: Enter the ID & Connect
- On the connecting PC, type the other PC's **9-digit Desk ID** and click **Connect Now**.
- If you see **"Waiting for Owner Approval"**, just ask the owner to approve your connection — it will connect automatically once approved.

### Step 4: Accept on the Owner PC
- When the incoming connection popup appears on the owner's PC, click **Accept** (you can also choose whether to allow remote control).
- To stop anytime, click **Disconnect** or simply close the window.

---

## Handy Shortcuts

| Shortcut | Action |
| --- | --- |
| `F11` | Toggle Fullscreen *(or push cursor to top edge in fullscreen to exit)* |
| `F9` | Toggle Remote Control ON / OFF |
| `H` | Toggle Performance HUD overlay |

---

## What's New in `v1.0.2`

- **Smoother High-Ping Streaming:** Adaptive RTT-aware keyframe cooldown (`800–2500 ms`) prevents keyframe storms over mobile hotspot and long-distance links.
- **Lower Bandwidth Usage:** Eliminated duplicate recovery requests during temporary packet-loss spikes.
- **Versioned Release Archives:** Automated builds now output versioned files (`RR-Desk-Windows-v1.0.2.zip` and `RR-Desk-Linux-v1.0.2.zip`).

<details>
<summary>Previous Changes (<code>v1.0.1</code>)</summary>

- Fixed **Recent Sessions** remove (`×`) button click handling.
- Improved high-ping connection stability with automatic handshake retries.
- Added throttled capture diagnostics in **Settings → Logs**.
- Improved empty Remote View status message while waiting for the first frame.
</details>

---

## Local Data Locations

- **Windows:** `%ProgramData%\RRD\`
- **Linux:** `~/.local/share/rrd/`
- **Received Files:** `~/Downloads/RRDesk Received/`

---

> © 2026 **RR Desk**. All rights reserved. Distributed as compiled binaries only.
