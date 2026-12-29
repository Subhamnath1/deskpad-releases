# DeskPad Changelog

All notable binary releases for **DeskPad Server Pro (Windows)** and **DeskPad (Android)**.

## v0.7.2 (Android) — 2026-12-29
### Fixed
- **Mobile Data Routing Override:** Bound both OkHttp WebSocket sockets and the Fast UDP (29781) DatagramSocket to the phone's local IPv4 address matching the target PC's /24 subnet (e.g. ndis0 USB tethering or p0 hotspot), preventing Android from routing LAN connections out through 4G/cellular (ccmni*).
- Verified live end-to-end with 4G Mobile Data enabled (10.168.87.12 -> 10.168.87.167:29780, TLS 1.2 + Fast UDP active).
## v0.7.1 — 2026-12-29
### Fixed
- **Stale IP After Hotspot/Wi-Fi Switch:** PC server now auto-detects IP changes every 3 seconds and updates the QR code, titlebar, mDNS announcement, and UDP 29782 beacon automatically.
- **Discovery Source IP Priority:** Android discovery now always prefers the real UDP sender IP (pkt.address.hostAddress) over the JSON payload field so stale IPs can never block connections.
## v0.7.0 — 2026-12-29
### Fixed
- **QR Code Scanning:** Switched PC QR encoding to `Ecc::LOW` with larger module size, crisp quiet zone, and click-to-enlarge; upgraded Android QR scanner with `FORMAT_QR_CODE` filtering, `1280×720` analysis, tap-to-focus, torch toggle, zoom toggle (`1×/1.5×/2×`), and auto-retry.
- **Wi-Fi Auto-Discovery:** Added `WifiManager.MulticastLock`, serialized mDNS resolution, dual-mode **UDP 29782** broadcast beacon, and fast `/24` TCP sweep fallback so PCs appear reliably on both routers and phone hotspots.
- **Keyboard `Win` / `Alt` / `Caps` / `Menu` & Symbols:** Added `KEYEVENTF_EXTENDEDKEY` flags and hardware scan codes (`MAPVK_VK_TO_VSC`) on Windows `SendInput`, deterministic left-side modifier ordering, automatic `Shift` handling for shifted symbols, standalone `Win` tap to open Start Menu, and `VK_CAPITAL` / `VK_APPS` support.
- **Firewall & Single Instance:** Installer cleans duplicate old rules, allows both `Private` and `Public` profiles (`TCP 29780`, `Fast UDP 29781`, `Discovery UDP 29782`, `mDNS UDP 5353`), and enforces a single-instance mutex.

### Added
- **Real Mouse Hold & Drag:** Press-and-hold `L` / `M` / `R` buttons, dedicated **`HOLD`** lock button, and trackpad double-tap-and-hold drag.
- **Full-Screen Landscape Keyboard:** Immersive landscape keyboard with the complete Mouse panel (trackpad, scroll bar, `L`/`M`/`R`, `HOLD`) docked on the right.
- **Closed-Source GitHub Updater & Changelog:** Default in-app updater connected directly to `Subhamnath1/deskpad-releases/releases/latest` with SHA-256 verification and one-click `Changelog` link.
- **Server Error Alerts:** Android now surfaces server error messages directly instead of failing silently.

### Changed
- Cleaner, minimal UI across PC and Android without cluttered feature/tutorial text or redundant labels.

## v0.6.x — 2026-12-29
- Complete Windows 11 Fluent GDI+ desktop UI redesign with double-buffered rendering, live FPS/CPU sparklines, cached QR rendering, smartphone illustration, and activity log console.
- Real connected phone name, Android version, and battery % reporting (zero extra permissions).
- Single-instance lock and `Private,Public` firewall rules (`v0.6.2`).

## v0.5.x — 2026-12-28
- 16-byte authenticated **Fast UDP mouse channel** (`port 29781`) with `timeBeginPeriod(1)` and smooth acceleration curve.
- Zero-copy `CreateDIBSection` binary push live screen streaming (`opcode 0x2`) with pinch-to-zoom (`1×–5×`), inverse coordinate mapping, and FNV-1a static-frame skip.
- Added **Hibernate (S4)** support across PC and Android (`v0.5.1`).
- Added in-app WinHTTP updater with SHA-256 verification (`v0.3.0`).

