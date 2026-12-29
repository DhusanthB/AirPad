# AirPad

**Turn an old iPad into a low-latency wireless or wired trackpad for Windows.**

![Version](https://img.shields.io/badge/version-3.5.1-blue)
![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6)
![iOS](https://img.shields.io/badge/iOS-12%20tested-lightgrey)
![Python](https://img.shields.io/badge/Python-3-3776AB)

AirPad gives unused iPads a second life as large multitouch input devices. It runs in Safari, with a lightweight Python receiver on Windows. Wi-Fi mode requires no jailbreak, while wired mode uses a Lightning cable and an SSH tunnel on a jailbroken iPad.

Originally developed on a **first-generation iPad Air (2013, A7, iOS 12.5.8)** and a Windows laptop. The project prioritizes responsiveness and compatibility with older hardware.

## Features

- **Wireless and wired modes** — connect over trusted local Wi-Fi or USB.
- **Low-latency input** — persistent WebSocket connection, immediate input dispatch, movement batching and native Windows SendInput.
- **Multitouch gestures** — scrolling, pinch zoom, double-tap drag and three-finger Windows shortcuts.
- **High-resolution scrolling** — vertical and horizontal scrolling, adjustable speed and direction, with traditional mouse-wheel mode as a fallback.
- **Minimal design** — a blank matte trackpad surface with rounded corners, light and dark themes, and persistent controls during normal trackpad use.
- **Full-screen focus mode** — tap the status light to expand the trackpad; tap it again to restore the interface.
- **Independent media and macro panels** — show either, both, or neither.
- **Saved preferences** — pointer sensitivity (2× by default), scroll speed, mode, direction, theme and panel visibility persist locally on the iPad.
- **Live diagnostics** — version, connection state, round-trip latency, reconnect and re-pair controls.
- **Unified Windows launcher** — choose Wi-Fi, wired USB or a dependency check; the original direct launchers remain available.

## Requirements

| | Wi-Fi mode | Wired mode |
| --- | --- | --- |
| Windows 10/11 PC with Python 3 | Required | Required |
| iPad with Safari | Required | Required |
| Trusted local Wi-Fi | Required | Not required |
| Lightning/USB cable | No | Required |
| Jailbroken iPad with OpenSSH | No | Required |
| Windows OpenSSH Client and Apple USB drivers | No | Required |
| `pymobiledevice3` | No | Required |

AirPad is designed for iOS 12 Safari and was developed with iOS 12.5.8. Other iPad and browser versions may work but have not all been tested.

## Installation

Download and extract the latest AirPad ZIP from the [Releases page](https://github.com/DhusanthB/AirPad/releases). Keep the Python files, launchers and `macros.json` together.

Double-click `Start.bat` to choose Wi-Fi mode, wired USB mode or Check Windows setup. The setup check reports installed dependencies without installing software or changing system settings. You can also use the individual launchers below.

### Wireless mode

1. Install [Python 3 for Windows](https://www.python.org/downloads/windows/) and enable **Add Python to PATH**.
2. Connect your iPad and Windows PC to the same trusted private Wi-Fi.
3. Choose Wi-Fi in `Start.bat`, or double-click `Start-AirPad.bat`.
4. If Windows Firewall asks, allow access on **Private networks only**.
5. Open the local address displayed by the receiver in Safari on the iPad.
6. Enter the displayed pairing key.

### Wired mode

1. On your own jailbroken iPad, install OpenSSH and replace any default mobile and root account passwords with strong passwords.
2. Install Apple Devices or iTunes for the Windows USB drivers, the Windows OpenSSH Client, and Python 3.
3. Install the USB helper on Windows:

   ```cmd
   python -m pip install pymobiledevice3
   ```

4. Connect the unlocked iPad to your PC with a USB cable and trust the computer.
5. Close any older AirPad or tunnel windows and choose wired USB in `Start.bat`, or double-click `Start-Wired.bat`.
6. Enter your iPad's mobile account SSH password when prompted. Verify the SSH host key on first connection.
7. On your iPad, open:

   ```text
   http://127.0.0.1:8765/
   ```

8. Enter the six-digit PIN displayed in the Windows window.

Keep the launcher running during use. Press `Ctrl+C` to stop the wired session.

### Home Screen app

In Safari, select **Share → Add to Home Screen**. Open AirPad from the new icon to remove Safari's navigation toolbar. The iOS system status bar may still be visible.

## Gestures

| Gesture | Action |
| --- | --- |
| One-finger movement | Move pointer |
| Tap | Left-click |
| Two-finger tap | Right-click |
| Double-tap, then hold and move | Drag |
| Two-finger vertical swipe | Vertical scroll |
| Two-finger horizontal swipe | Horizontal scroll |
| Pinch in/out | Zoom out/in (Ctrl + wheel) |
| Three-finger swipe right/left | Switch applications |
| Three-finger swipe up | Windows Task View |
| Three-finger swipe down | Show desktop (toggle) |
| Tap status light | Enter or exit full-screen focus mode |

Zoom, horizontal scrolling and high-resolution scrolling depend on the application receiving the input. The scroll axis locks once a two-finger scrolling gesture begins.

## Controls and customization

Tap **Media** or **Shortcuts** to independently display each panel. The AirPad title, toolbar, theme button and enabled panels remain visible during trackpad use. Tap the status light to enter full-screen focus mode, which hides the controls but retains the rounded trackpad and status light.

Open **Gestures** to view the complete reference and adjust the following settings:

- Pointer sensitivity: 0.4×–3.0× (default 2.0×).
- Scroll speed: 0.4×–2.5× (default 1.0×).
- Scroll mode: Smooth or Traditional.
- Scroll direction: Natural or Reverse.
- Reset trackpad settings: restores the defaults without changing pairing, theme or panel visibility.

Existing saved sensitivity values are preserved when upgrading. Use the top-right theme button to switch between light and dark mode.

The default shortcut panel includes Copy, Paste, Undo, Save, Switch app, Task View, Screenshot, Explorer, Close tab, New tab, Find and Lock PC.

To customize the buttons, edit `macros.json`:

```json
[
  {
    "label": "Copy",
    "keys": ["CTRL", "C"]
  },
  {
    "label": "Screenshot",
    "keys": ["WIN", "SHIFT", "S"]
  }
]
```

Restart the receiver after making changes. Each macro sends a shortcut of one to four supported virtual keys; macros do not run arbitrary shell commands.

## Status light and troubleshooting

The status light sits in the upper-right corner of the trackpad and stays visible in full-screen mode.

| Color | Pattern | Meaning |
| --- | --- | --- |
| Green | Steady | Connected |
| Amber | Slow pulse | Connecting |
| Blue | Slow pulse | Pairing required |
| Red | Flash | Disconnected |
| Red | Double flash | Pairing rejected |
| Purple | Steady | Replaced by another session |

Go to **Gestures → Troubleshoot** to check the version, connection state, test network round-trip latency, reconnect or pair again. Exit full-screen mode using the light first.

- **Cannot connect using Wi-Fi:** check the receiver is running, both devices are on the same trusted network, and Windows Firewall permits private-network access.
- **Cannot connect using USB:** unlock the iPad, check the cable, confirm OpenSSH is running, and ensure the launcher accepted your SSH password. Restart the wired launcher if the USB tunnel itself stops.
- **Missing dependencies:** choose Check Windows setup in `Start.bat` to check Python, the USB helper and the OpenSSH client.
- **Port already in use:** stop older AirPad sessions. Do not terminate unrelated programs using those ports.
- **Scrolling still jumps:** try changing the scroll mode or speed; some Windows applications only process full wheel notches.
- **Elevated app ignores input:** Windows may reject input sent by a lower-privilege process. AirPad does not bypass Windows security restrictions.

## How it works

```mermaid
flowchart LR
    A[iPad touch events] --> B[Safari gesture processing]
    B --> C[Persistent WebSocket]
    C --> D[Python receiver]
    D --> E[Windows SendInput]
    E --> F[Cursor and keyboard events]
```

In wired mode, the WebSocket is carried through a local-only SSH reverse tunnel over Apple's USB multiplexing connection. In Wi-Fi mode, Safari connects directly to the receiver's private LAN address. Gesture processing runs in the browser; Windows receives validated mouse and keyboard commands rather than raw touch coordinates.

The receiver uses Python's standard library; the USB launcher additionally uses `pymobiledevice3` and the Windows SSH client.

## Security

- AirPad is intended for trusted, local use. Do not expose or forward its port to the internet.
- Wi-Fi mode uses local HTTP and WebSockets without encryption. Wired mode uses the SSH tunnel.
- Wi-Fi mode uses a random long pairing key; localhost wired mode uses a random six-digit PIN with a failed-attempt limit.
- Pairing credentials are regenerated at each receiver startup. SSH passwords are not stored by AirPad.
- Only the most recently authenticated client can control the receiver.
- Close AirPad when it is not in use.

## Project files

| File | Purpose |
| --- | --- |
| `airpad.py` | Web interface, WebSocket receiver, gesture-to-input processing and Windows input backend |
| `wired.py` | USB forwarder and SSH launcher |
| `Start.bat` | Mode selection and dependency checks |
| `Start-AirPad.bat` | Windows Wi-Fi launcher |
| `Start-Wired.bat` | One-click wired launcher |
| `macros.json` | Configurable shortcut buttons |
| `README.txt` | Detailed local setup instructions |

## Version history

Versions are listed by their development archive filenames. Older archives preserve the original implementation; use the latest version for routine use.

| Version | Archive | Main changes |
| --- | --- | --- |
| **3.5.1** | `AirPad-3.5.1.zip` | Default sensitivity increased to 2×; existing preferences preserved |
| 3.5 | `AirPad-3.5.zip` | Persistent controls, horizontal scrolling, reverse direction, improved reconnect, reset settings and unified launcher |
| 3.4.3 | `AirPad-3.4.3.zip` | Rounded edges and matte design retained in full-screen mode |
| 3.4.2 | `AirPad-3.4.2.zip` | Full-screen focus mode via the always-visible status light |
| 3.4.1 | `AirPad-3.4.1.zip` | Status light moved into the trackpad surface |
| 3.4 | `AirPad-3.4.zip` | High-resolution scrolling, status indicators and diagnostics |
| 3.3 | `AirPad-3.3.zip` | Optimized input dispatch, SendInput batching and session management |
| 3.2 | `AirPad-3.2.zip` | Centered compact toolbar, auto-hide and black dark theme |
| 3.1 | `AirPad-3.1.zip` | Minimal interface, independent panels, gesture guide and themes |
| 3.0 | `AirPad-3.zip` | Multitouch gestures, macros, media controls and one-click USB launcher |
| 2.1 | `AirPad-2.1.zip` | Six-digit wired pairing PIN |
| 2.0 | `AirPad-2.zip` | Persistent WebSocket transport |
| 1.0 | `AirPad.zip` | Initial wireless trackpad |

## Development status

AirPad is an experimental personal project developed with AI assistance and hands-on testing. Earlier versions have been tested on a real iPad Air and Windows laptop. Version 3.5 passed simulated client gesture and settings tests, as well as local WebSocket and dry-run receiver tests. Version 3.5.1 passed Python and JavaScript syntax checks. Physical-device validation of these latest versions, including native Windows input, horizontal scrolling, and the unified Windows launcher, remains pending.

Bug reports and feature suggestions are welcome through the repository's Issues page.
