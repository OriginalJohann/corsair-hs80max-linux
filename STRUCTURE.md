# Project Structure – corsair-hs80max-linux

GNOME extension + background service for the Corsair HS80 Max headset:
connection status, battery level, and volume-app integration in the GNOME systray.

```
corsair-hs80max-linux/
├── AGENTS.md                  # Agent instructions & workflow guidelines
├── INSTRUCTIONS.md            # Original task specification
├── NIXOS-SETUP.md             # Guide: module integration into a flake NixOS config
├── install.sh                 # Installer for non-NixOS systems (udev, user unit, extension)
├── README.md                  # Project overview (updated in Phase 3)
├── STRUCTURE.md               # This file – keep in sync with changes
├── plans/                     # Planning & audit files
├── flake.nix                  # Flake: exposes nixosModules.hs80max (no own inputs — tracks host nixpkgs)
├── vscode_shell.nix           # VSCode-integrated dev shell (import <nixpkgs> based)
├── .agents/skills/            # Repo-local skills (ponytail family, git-ignored) — see Key Facts
├── resources/
│   ├── battery-protocol.md    # HS80 Max HID battery protocol (verified)
│   ├── produktblatt.pdf       # Product datasheet
│   ├── reference_corsair_device.hpp     # Protocol reference (Sapd/HeadsetControl)
│   └── reference_corsair_void_v2w.hpp   # Protocol reference (Sapd/HeadsetControl)
├── shells/
│   ├── dev.nix                # Nix development shell (python3, pydbus, dbus, wireplumber)
│   └── test.nix               # Nix test shell (python3, pytest, pydbus) – runs the pytest suite
├── service/                   # Background service (Python, D-Bus) – Phase 1
│   ├── hs80max_service/
│   │   ├── __init__.py
│   │   ├── main.py            # Daemon entry point + Poller (orchestration, sticky state)
│   │   ├── hid_protocol.py    # HID I/O (open/read/write) + wake/battery/mic commands
│   │   ├── connection.py      # Connection-mode detection (dongle vs. USB-C)
│   │   └── dbus_api.py        # D-Bus interface com.corsair.hs80max + status file
│   ├── nixos/
│   │   └── hs80max.nix        # NixOS module (udev + user service + GNOME extension)
│   ├── hs80max.service        # systemd user unit (single source for both install paths)
│   ├── test_dbus.sh           # E2E D-Bus test script
│   ├── test_dbus_signal.py    # Status-file & thread-safety tests (no hardware)
│   └── test_hid_protocol.py   # Pytest unit tests (HID protocol, no hardware)
├── extension/                 # GNOME Shell extension (Shell 50–51) – Phase 2
│   ├── metadata.json
│   ├── extension.js           # D-Bus client (com.corsair.hs80max) + status-file
│   │                          # monitor (live updates) + tray UI (see Key Facts)
│   ├── stylesheet.css
│   └── icons/
│       ├── headset-disconnected-symbolic.svg
│       ├── headset-connected-symbolic.svg
│       ├── mic-mute-symbolic.svg
│       └── mic-unmute-symbolic.svg
└── scratchpad/                # Temporary files (deleted before final commit)
```

## Key Facts

- Dongle: USB `1b1c:0a97`, HID control on **interface 4** → `/dev/hidraw1`
- Battery: proprietary HID protocol (see `resources/battery-protocol.md`), no USB Battery SUD
- D-Bus service name: `com.corsair.hs80max` (session bus)
- Status file: `$XDG_RUNTIME_DIR/hs80max/status.json` (live data path for the extension; rewritten on every status change and refreshed at most every 60 s to keep the mtime fresh)
- Volume app: GNOME system sound panel (`gnome-control-center sound`)
- Extension UUID: `hs80max@originaljohann.dev`
- Tray UI (`extension/extension.js`): `PanelMenu.Button` via `Main.panel.addToStatusArea(name, button, 1, 'left')` — the shell's own PanelMenuButton toggle behavior, like the appindicator extension
- Skills: repo-local `.agents/skills/` (ponytail family, git-ignored, diverged from the npm/Home-Repo copies — read the local one for this repo's skill behavior)
