<p align="center">
  <img src="RRDeskLOGO.png" alt="RR Desk Logo" width="120" />
</p>

<h1 align="center">RR Desk — Rust Remote Desk</h1>

<p align="center">
  <b>Fast. Lightweight. Encrypted. Zero Setup.</b><br/>
  Standalone <b>Windows ↔ Linux</b> remote desktop built in Rust — share a 9-digit Desk ID and connect anywhere.
</p>

---

## Downloads

| Platform | File | Size |
| --- | --- | --- |
| **Windows (x64)** | [`RR-Desk.exe`](./RR-Desk.exe) | Standalone executable |
| **Linux (x64)** | [`RR-Desk`](./RR-Desk) | Standalone binary |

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
   *(For screen capture & input on Linux, make sure `gnome-screenshot` / `grim`, `ffmpeg`, `imagemagick`, and `xdotool` / `ydotool` are installed if needed.)*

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
