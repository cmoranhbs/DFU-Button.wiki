# How It Works

## Overview

```
DFU Button.app ──XPC──▶ dfu-daemon (root, launchd)
                              │  AppleHPMLib IOKit plug-in
                              ▼
                     this Mac's USB-C port controller
                              │  USB-PD vendor message on the cable
                              ▼
                     target's port controller ──▶ target reboots into DFU
```

Every Apple Silicon Mac and USB-C iPad has a USB-C **port controller** that handles USB Power Delivery (USB-PD). USB-PD lets the two ends of a cable exchange **Vendor Defined Messages (VDMs)**. Apple's port controllers accept a few Apple-specific VDMs, including "reboot" and "reboot into DFU". They act on these in their own firmware, whatever the main processor is doing.

DFU Button asks **this** Mac's port controller to send that VDM down the cable. This is the technique pioneered by [macvdmtool](https://github.com/AsahiLinux/macvdmtool) (Asahi Linux), based on [ThunderboltPatcher](https://github.com/osy/ThunderboltPatcher) (osy86). DFU Button's helper code is a C port of macvdmtool's DFU path.

## The port controller interface

macOS publishes each port controller as an IOKit service of class `AppleHPM`, with an `RID` (port index). Each one exposes the private user-client plug-in `AppleHPMLib` from `/System/Library/Extensions/AppleHPM.kext`:

| | |
|---|---|
| Plug-in type UUID | `12A1DCCF-CF7A-4775-BEE5-9C4319F4CD2B` |
| Interface UUID | `C13ACDD9-209E-4B01-B7BE-E05CD883C7B1` |
| Methods used | `Read(chip, reg, buf, len)`, `Write(chip, reg, buf, len)`, `Command(chip, fourCC)` |

Registers and commands used:

| Register | Use |
|---|---|
| `0x03` | Firmware mode, 4 ASCII characters (`APP `, `DBMa`, …) |
| `0x09` | Command data in, and result out (low 4 bits: 0 = success) |
| `0x3F` | Connection status: bit 0 = connected, bit 1 = this Mac is the power sink |
| `0x4D` | Last received VDM: `[sequence][header][data…]` |

| Command | Use |
|---|---|
| `LOCK` | Unlock with a 4-byte key: the first four characters of the Mac's board name (e.g. `J314` from `J314AP`) |
| `Gaid` | Reset, used if the first unlock fails |
| `DBMa` | Enter (`01`) or leave (`00`) debug mode, which is needed to send VDMs |
| `VDMs` | Send a VDM: `[0x30 | word count][words…]` |

## The sequence

1. **Pick the port.** Use the port the app selected, which is passed with the request (e.g. `Port-USB-C@2`). Without one, list every `AppleHPM` controller, keep USB-C ports, never MagSafe, with a **supported** device that isn't already in DFU (see [Device detection](#device-detection-no-root-needed)), and prefer `RID 0`. Either way, require the connection bit in register `0x3F`.
2. **Unlock** with `LOCK`, falling back to `Gaid` and a second `LOCK`.
3. **Enter debug mode** with `DBMa 01`, then confirm register `0x03` reads `DBMa`.
4. **Send the VDM** with `VDMs`:

   | Request | Words |
   |---|---|
   | DFU | `05AC8012 00000106 80010000` |
   | Reboot | `05AC8012 00000105 80000000` |

   `05AC` is Apple's USB vendor ID, and `8012` marks a structured Apple VDM.
5. **Wait for the acknowledgement.** Poll register `0x4D` for up to 1 second, until the sequence byte changes. The reply header must equal the request header with bit `0x40` set (`05AC8052`, "ACK").
6. **Leave debug mode** with `DBMa 00`. This always runs, even after an error. SIGINT, SIGTERM and SIGHUP are blocked between steps 3 and 6, so an interrupted run can't leave the controller stuck in debug mode.

## Device detection (no root needed)

The app works out what's connected without root, every 1.5 seconds:

- **Which port, and what's on it.** `dfu-helper detect` walks the IOKit registry under each port controller. It reports the port name (`Port-USB-C@1`) and the partner's product name, read from the `AppleUVDM` node's `Product` property (for example `iPad`).
- **Every device, named and classified.** `dfu-helper list` gives each port's device a name. It uses the `AppleUVDM` product name if there is one, then the Thunderbolt/USB4 `Device Model Name` (e.g. `Studio Display`), then a generic "Apple device" or "USB-C device". A device is **supported** only if it speaks Apple's VDM protocol **and** its USB-PD Discover Identity header has bit 31 ("USB communications capable as host") set. Macs and iPads have it; displays, adapters and docks don't. As a backstop, names containing Display, Adapter, Dock, Hub or Cable are also treated as unsupported. The root helper enforces this too: `dfu` only ever targets a supported device. `reboot` prefers supported devices, but can also restart other Apple devices, so a device in DFU can always be brought back.
- **iPad on USB.** It looks for an Apple (`idVendor 0x05AC`) `IOUSBHostDevice` whose `USB Product Name` is `iPad`. The app filters in code, because IOKit's USB matching ignores the vendor ID unless a product ID is given too.
- **In recovery mode.** It looks for USB devices `05AC:1280` to `05AC:1283` ("Apple Mobile Device (Recovery Mode)"), linked to their port the same way as DFU devices (below). Their serial number string carries the chip ID, the ECID and the device's serial number (`SRNM:[…]`).
- **Already in DFU, and on which port.** It looks for USB device `05AC:1227` ("Apple Mobile Device (DFU Mode)"). Its serial number string carries the chip ID, e.g. `CPID:8112 … ECID:…`; the app shows only the CPID. To find **which USB-C port** it's on, the helper walks up from the USB device to its USB controller port entry (e.g. `usb-drd1-port-hs`). That entry's `UsbIOPort` property holds the IOService path of the USB-C port it serves (`…/Port-USB-C@2`). The same link gives normally attached Apple devices their USB name, such as `iPad`. A `reboot` is only sent to a device whose port is known, or when only one device could be meant.
- **Already in DFU, on newer Macs.** Some newer Macs, such as the MacBook Pro with M5 Pro (`Mac17,12`), don't show `05AC:1227` in DFU mode. They show Apple's **Debug USB** device, `05AC:1881`, whose serial number string is empty, so it carries no chip ID or ECID. The helper links it to its port the same way, and reports it with its USB location ID. The app then asks Apple Configurator (`cfgutil get bootedState deviceType ECID locationID`, about a second, cached for a few seconds) whether the device at that location is in DFU or recovery mode, and for its ECID and model. The chip ID comes from [ipsw.me](https://ipsw.me), by model. Without Apple Configurator, a Debug USB device is shown as in DFU mode.

## Downloads, Jamf Pro and updates

These run in the app, as you, never in the privileged helper:
- **Software downloads** for Erase and Restore use `/usr/bin/curl`. It runs with `--continue-at -` to resume, and `--speed-limit 2000000 --speed-time 20` to drop a slow connection, in a loop that reconnects. HTTPS is required, for redirects too. CryptoKit then checks the file's SHA-256. See [Erase and Restore](Erase-and-Restore#when-dfu-button-downloads-the-software).
- **Jamf Pro** lookups use `URLSession`, with an OAuth client-credentials token. See [Jamf Pro](Jamf-Pro#requests-it-makes).
- **The update check** reads `https://api.github.com/repos/cmoranhbs/DFU-Button/releases/latest`, at most once a day.

## Process layout

| Component | Runs as | Role |
|---|---|---|
| `DFU Button` (SwiftUI) | you | UI, detection, Touch ID, registering the helper, XPC client |
| `dfu-daemon` | root, via launchd | XPC service. It links the hardware code in-process and accepts only `dfu` and `reboot`. |
| `dfu-helper` | you (or root via `sudo`) | Command-line tool: `detect` for the app, plus `status`, `dfu` and `reboot` for manual use. In ad-hoc builds, the app also runs it as root through the admin-password fallback. |

See [Security](Security) for how these pieces trust each other.
