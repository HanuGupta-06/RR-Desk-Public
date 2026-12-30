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
| **Windows (x64)** | [`RR-Desk.exe`](./RR-Desk.exe) | Standalone executable |
| **Linux (x64)** | [`RR-Desk`](./RR-Desk) | Standalone binary |

### What's New in `v1.0.2`
- **Smoother High-Ping Streaming:** Adaptive RTT-aware keyframe cooldown (`800–2500 ms`) prevents keyframe storms over relay/mobile hotspot links.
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

## Quick Start

### Windows
1. Download **`RR-Desk.exe`**.
2. Double-click to run (click **Yes** on the Administrator prompt).
3. Share your **9-digit Desk ID** — or enter someone else's ID and click **Connect Now**.

### Linux (Ubuntu / Fedora / Debian / Zorin / Arch)
1. Download **`RR-Desk`**.
2. Run:
   ```bash
   chmod +x RR-Desk
   ./RR-Desk
   ```
   *(For best performance on Ubuntu GNOME, select **Ubuntu on Xorg** at login.)*

---

## Why RR Desk?

- **One File, Zero Clutter** — No external installers, no complicated IP or port setup.
- **Built for Real Internet** — Works smoothly across local Wi-Fi, home routers, and long-distance mobile hotspots.
- **End-to-End Encrypted** — TLS 1.3 (QUIC over UDP) with interactive **Accept / Decline** approval before anyone sees your screen.
- **Low Data, Crisp Text** — Smart hybrid compression keeps text razor-sharp and bandwidth low.
- **Everyday Essentials Built In** — Background clipboard sync (text & files), multi-file transfer with live speed bar, fullscreen mode, and recent session cards.

---

## Handy Shortcuts

| Shortcut | Action |
| --- | --- |
| `F11` | Toggle Fullscreen *(or push cursor to top edge in fullscreen to exit)* |
| `F9` | Toggle Remote Control ON / OFF |
| `H` | Toggle Performance HUD overlay |

---

## Local Data Locations

- **Windows:** `%ProgramData%\RRD\`
- **Linux:** `~/.local/share/rrd/`
- **Received Files:** `~/Downloads/RRDesk Received/`

---

> © 2026 **RR Desk**. All rights reserved. Distributed as compiled binaries only.
