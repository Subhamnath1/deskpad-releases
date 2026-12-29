# DeskPad Changelog

All notable binary releases for **DeskPad Server Pro (Windows)** and **DeskPad (Android)**.

## v1.0.0 — 2026-12-29 (Major Milestone Release)
### Fixed
- **Shift Symbol Keys (`/` → `?` & full ANSI punctuation):** Pressing `Shift` on the keyboard now dynamically swaps all number and symbol key legends (`1→!`, `2→@`, `3→#`, `4→$`, `5→%`, `6→^`, `7→&`, `8→*`, `9→(`, `0→)`, `-→_`, `=→+`, `[→{`, `]→}`, `\→|`, `;→:`, `'→"`, `,→<`, `.→>`, `/→?`, `` `→~ ``) with subtle top-right secondary legends, and sends the exact shifted Unicode symbol reliably on every keyboard layout.
- **Sidebar Bottom Anchoring (Windows):** Ensured the `SERVER: ONLINE` status card and `Pause Server` button stay cleanly visible without clipping.
### Added — Skins & Upgrades (Both Platforms)
- **32 Android Skins:** Expanded to **8 App skins** (`Arctic`, `Volt`, `Midnight`, `Emerald`, `Sunset`, `Cyber Purple`, `Rose Gold`, `Graphite OLED`), **8 Touchpad skins** (added `Sunset`, `Matrix`), **8 Keyboard skins** (added `Sakura Pink`, `Retro Cream`, `Matrix Green`, `Arctic Frost`), and **8 Controller skins** (added `Gold Elite`, `Cyberpunk`, `Crimson Fury`, `Emerald Viper`) with live color swatch dots in Settings!
- **8 Distinct Windows PC Skins:** Hand-tuned palettes for `Fluent Light`, `Midnight Dark`, `Emerald Studio`, `Royal Indigo`, `Nordic Frost`, `Cyberpunk Dark`, `Warm Amber`, and `OLED Pitch Black` with live switching.
- **Quick Snip Macro (Android):** Added `Snip` (`Win+Shift+S`) to the keyboard macro bar.
- **PC Keyboard Shortcuts (Windows):** Added `F5` (refresh IP & QR), `Ctrl+L` (clear activity log), and `Ctrl+Shift+Q` (Zen QR mode) alongside `F11`, `Ctrl+R`, `Ctrl+P`, `Ctrl+S`, and `Ctrl+1..7`.
## v0.8.3 (Android Signed Release) — 2026-12-29
### Major Redesign — Interactive Spotlight Tutorials & Onboarding
- **Real Spotlight Coach-Marks:** Dimmed overlay with transparent rounded cutout shining directly onto the real live controls (trackpad, Hold/mouse buttons, feature dock, monitor button, F1–F12 keyboard, side mouse, customize icons, left stick, RT trigger, aim stick) with animated radar rings, marching dashed neon border, smart portrait/landscape positioning, segmented progress bar, slide transitions, and confetti celebration bursts.
- **8 Bespoke 2.5D Interactive Practice Simulations:** Neon-comet trailing cursor swipe, physical 2.5D Hold button with `0° → 360°` charge ring, extruded 2.5D mechanical `CTRL` keycap (`×2 Tap` → `LOCKED`), glowing `F1–F12` sweep, 4-quadrant `W/A/S/D` stick challenge, analog `RT` trigger pressure meter (`0% → 100%`), and mini screen zoom.
- **Animated Interactive Onboarding:** Replaced old static text cards (and outdated `0.3.0.exe` copy) with a 4-stage interactive animated welcome tour (encrypted Phone↔PC wave link, tap-to-pair radar discovery, draggable neon mini-trackpad, and animated keyboard/thumbstick preview).
## v0.8.2 (Android Signed Release) — 2026-12-29
### Upgraded
- **Animated Interactive Tutorials:** Replaced static tutorial cards with animated gesture demos (cursor swipe, hold ripple, analog stick tilt, double-tap ripple) plus a live interactive practice stage where users perform each action themselves (`Nice! Got it ✓`).
## v0.8.1 (Android Signed Release) — 2026-12-29
### Security & Packaging
- **Official Release-Signed APK:** Built with `isDebuggable = false` and signed with a dedicated **4,096-bit RSA (`SHA384withRSA`)** release keystore (v1 + v2 + v3 signing enabled).
- **Smaller Binary:** Reduced APK size from `41.02 MB` (debug) to `34.31 MB` (release).
- **One-Time Migration Note:** If you have an older debug-signed DeskPad build (`<= v0.8.0`) installed, uninstall it once before installing `v0.8.1`. All future signed releases will update in-place seamlessly.
- **Certificate SHA-256:** `79:0D:6F:4C:CA:F4:F9:BE:5F:00:7C:C4:69:9C:12:0D:41:0F:2E:49:99:3F:28:E1:17:A3:15:37:EB:EB:1B:CD`
## v0.8.0 (Android) — 2026-12-29
### Major Upgrade (55+ Improvements)
- **Full-Screen Keyboard & Mouse:** 4 themes (Obsidian Lime, Midnight Blue, Crimson Cyber, Classic Slate), live Customize drawer, split ratio slider (60%–82%), mouse left/right swap & hide toggle, F1–F12 row toggle, quick macro bar (Undo, Redo, Copy, Paste, Cut, All, Alt+Tab, Win+D, TaskMgr), arrow keys toggle, key spacing/roundness/font scale, keypress glow, double-tap sticky modifier lock, key repeat on hold (Backspace, Space, arrows).
- **Console Controller / Gamepad:** 4 skins (Xbox Carbon, DualSense Blue, Neon Joy, Stealth OLED), 3 layout modes (Pro Dual-Stick, Classic D-Pad, FPS Shooter), 4 one-tap game presets (FPS, Racing, Platformer, MOBA), Turbo rapid-fire, analog stick deadzone/size/aim sensitivity/invert Y, button scale, opacity, D-pad & key-hint toggles, and 15-input remapping.
- **Interactive Tutorials:** Branded multi-step walkthroughs for Control, Full-Screen Keyboard, and Controller (auto-show first time, ? button to replay).
- **Settings & Persistence:** All new options persisted in DataStore, haptic strength selector (Off/Subtle/Strong), Replay All Tutorials, and Reset Customization to Defaults.
- **Note:** Windows server stays on 0.7.7 (independent platform update detection).
## v0.7.7 — 2026-12-29
### Upgraded
- **Full-Screen Keyboard & Mouse (Android):** Added a dedicated top function row (Esc, F1–F12, PrtSc, Del), bottom arrow cluster, full-height responsive mechanical keycaps filling 100% of the screen, and immersive landscape mode (status/nav bars hidden).
- **Console Controller / Gamepad (Android):** Redesigned with LT/LB/RB/RT shoulder triggers & bumpers (LT/RT default to Right/Left mouse click), center SELECT/HOME/START bridge, draggable Left Analog Stick (WASD), sculpted Cross D-Pad, color-coded Y/X/B/A diamond buttons, and Right Aim/Camera Analog Stick (smooth mouse look), plus customizable mapping for all 15 inputs.
- **Force-Update Popup (Android & Windows):** Non-dismissible **Update Required** modal ensures users always stay on the latest version (with live download progress bar and automatic silent install on Windows).
- **Independent Platform Update Checks (Android & Windows):** Both updaters now inspect /releases?per_page=10 and match their own .apk/.exe assets cleanly.
## v0.7.6 (Android) — 2026-12-29
### Fixed
- **Full-Screen Keyboard & Gamepad Rotation Crash:** Added ndroid:configChanges="orientation|screenSize|screenLayout|smallestScreenSize|keyboardHidden" on MainActivity and ememberSaveable overlay flags so rotating to landscape no longer destroys the activity, drops the connection, or kicks you back to portrait.
- **Gamepad Upgrades:** Upgraded LB/RB shoulder buttons from single-tap to true press-and-hold, added visual pressed feedback & haptics, added BackHandler to exit cleanly, and auto-releases any held keys on exit.
- **Full-Screen Keyboard:** Added BackHandler for clean exit back to the remote screen.
## v0.7.5 — 2026-12-29
### Improved
- **Silent Automatic In-Place Updates (Windows):** In-app updates now ask once for Windows admin permission (unas), close the running app automatically, install silently with no setup wizard, and relaunch the updated app automatically.
- **Reliable Boot Autostart (Windows):** Moved startup registration to HKLM\Software\Microsoft\Windows\CurrentVersion\Run with --autostart so DeskPad Server Pro starts quietly in the system tray on every PC boot.
- **UI Polish (Windows):** Fixed _ mnemonic rendering on labels (Advanced Settings & Updates, Appearance & Behavior, Refresh IP & QR).
- **Updater Safety (Android):** Quietly stays up to date if a release has no Android APK asset.
## v0.7.4 — 2026-12-29
### Added
- **Plain In-App Updater (Android):** Automatic silent startup check, compact one-tap update banner on Home, and clean **App Updates** card in More with live download progress bar and native APK installer (FileProvider). No links shown and no URL editor.
### Improved
- **Clean Plain Updater UI (Windows):** Removed the update URL box, changelog link, and About URL so updates are handled cleanly in one click with plain status text.
- Fixed stale 0.4.0 version badge on Android's More tab (now reads the real app version dynamically).
## v0.7.3 — 2026-12-29
### Fixed (Internet Speed, Stability & Connection Reliability)
- **Stopped 4G/Hotspot Discovery Flood (Android):** Discovery now strictly ignores cellular/VPN interfaces (ccmni*, mnet*, pdp*, wwan*, 	un*), binds UDP 29782 beacons and TCP fallback probes directly to real LAN interfaces, pauses sweeping once any PC is found (chunk size 8, 25ms yield, 30s backoff), and stops discovery completely while connected.
- **Eliminated Stale Connection Glitches (Android):** Added monotonic connectionGen token so old onFailure/onClosed callbacks can never overwrite a new connection attempt, replaced hardcoded /24 matching with true CIDR prefix matching, and added ConnectivityManager 
etwork.bindSocket(...) to override cellular routing on Wi-Fi, hotspot, and USB tethering.
- **Quieted PC mDNS Traffic (Windows):** Raised periodic mDNS multicast announce from 6s to 45s, rate-limited replies to max 1/s (unicast only), and silenced announcements while a phone is connected.
- **Fixed Screen Stream Thread Crash & UI Version Strings (Windows):** Joined any previous screen-stream thread before restarting, fixed the double- (v0.7.1) update pill typo, and unified Windows & Android versions to 0.7.3.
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

