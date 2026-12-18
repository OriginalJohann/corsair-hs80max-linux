---
type: note
updated: 2026-11-06
tags: [gnome, python]
---

# corsair-hs80max-linux

Part of the **flosDevBox** hub repo: [github.com/OriginalJohann/flosDevBox](https://github.com/OriginalJohann/flosDevBox)

GNOME integration for the **Corsair HS80 Max** headset: a background service that
reads connection status, battery level and microphone state from the wireless
USB dongle, plus a GNOME Shell extension that displays them in the top bar.

The HS80 Max has no standard USB battery reporting (no Battery SUD) — the
status is read from the dongle over a proprietary HID protocol on
`/dev/hidraw` (see `resources/battery-protocol.md`).

## Features

- **Connection status** – `disconnected`, `off` (dongle present, headset off)
  or `connected`
- **Battery level** – percentage, polled from the dongle (`-1` = unavailable)
- **Microphone state** – muted / unmuted
- **GNOME top-bar icons** – two symbolic icons (connection, microphone) to the
  left of the systray, plus battery percentage; clicking opens a detail popup
- **Volume mixer** – the connection icon opens the GNOME system sound panel (`gnome-control-center sound`)
- **Live updates** – the extension refreshes whenever the service publishes a
  status change (via a watched status file), with a 1-minute fallback poll

## Architecture

```
┌─────────────────────┐         ┌──────────────────────────────┐
│  /dev/hidraw (dongle) │  HID   │  hs80max.service (Python)    │
│  1b1c:0a97, ifc. 4   │◄──────►│  systemd *user* daemon       │
└─────────────────────┘         │  • polls & decodes status    │
                                 │  • writes status.json        │
                                 │  • exposes D-Bus API         │
                                 └───────────┬──────────────────┘
                                             │ com.corsair.hs80max (session bus)
                                             ▼
                                 ┌──────────────────────────────┐
                                 │  GNOME extension             │
                                 │  hs80max@originaljohann.dev  │
                                 │  top-bar icons + popup UI    │
                                 └──────────────────────────────┘
```

| Component | Role |
|---|---|
| `service/hs80max_service/` | Python daemon (`pydbus`): HID protocol I/O, connection-mode detection, D-Bus API `com.corsair.hs80max` (properties `Mode`, `Battery`, `MicMuted`, `UpdatedAt`) and an atomically written `$XDG_RUNTIME_DIR/hs80max/status.json` that the extension watches. |
| `service/hs80max.service` | systemd user unit (started at login, `Restart=on-failure`). |
| `service/nixos/hs80max.nix` | NixOS module: udev rule, systemd user unit and the GNOME extension as a system-wide Nix package, in one option. |
| `extension/` | GNOME Shell extension (Shell 50–51) — D-Bus client + top-bar UI with symbolic icons. |
| `resources/` | Protocol research, datasheet and reference sources. |
| `shells/dev.nix` | Nix development shell (python3, pydbus, gi, dbus, wireplumber). |

Requirements, deployment (NixOS/non-NixOS), verification and development steps moved
to the User Handbook: `HANDBOOK.html` in the repo root.

## Project layout

See [`STRUCTURE.md`](./STRUCTURE.md) for the full annotated file tree.

