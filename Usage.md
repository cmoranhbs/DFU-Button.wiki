# Usage

## The main window

DFU Button checks every 1.5 seconds what's attached to this Mac's USB-C ports, and updates the window to match.

| Status line | Meaning |
|---|---|
| ⚪ **No device connected** | No Apple device on any USB-C port. The text below assumes you're connecting a Mac. |
| 🟢 **Mac connected on Port-USB-C@N** | An Apple Silicon Mac is attached. |
| 🟢 **iPad connected on Port-USB-C@N** | An iPad is attached. |
| 🟢 **Apple device connected on Port-USB-C@N** | An Apple device is attached, but it couldn't be identified. It's treated as a Mac. |
| 🟢 **iPad / Mac / Device in DFU mode (chip XXXX)** | A device is already in DFU mode. The window switches to the DFU panel. |

<p align="center"><img src="https://raw.githubusercontent.com/cmoranhbs/DFU-Button/main/docs/main-window.png" width="380" alt="Main window"></p>

### Restarting a device in DFU mode

1. Connect the target (see [Finding the DFU port](#finding-the-dfu-port)).
2. Wait for the green dot.
3. Click the big **DFU** button, or press **Return**.
4. Confirm with **Touch ID** (or click **Use Password…**).
5. The target restarts straight into DFU mode: its screen stays dark. A few seconds later the window switches to the **DFU panel**.

## The DFU panel

<p align="center"><img src="https://raw.githubusercontent.com/cmoranhbs/DFU-Button/main/docs/dfu-panel.png" width="380" alt="DFU panel"></p>

When a device is in DFU mode (USB ID `05AC:1227`, "Apple Mobile Device (DFU Mode)"), the window offers two options:

- **Open Apple Configurator**: launches Apple Configurator, where the device shows up as **DFU**. There you can **Revive** it (reinstall firmware, keep data) or **Restore** it (erase and reinstall). If Apple Configurator isn't installed, this button reads **Get Apple Configurator** and opens the Mac App Store.
- **Exit DFU and Restart**: sends the reboot message to the device, so it starts up normally. This also asks for Touch ID.

The status line shows the chip ID from the device's DFU USB serial number, for example `chip 8027` for A12X/A12Z or `chip 8103` for M1.

## Finding the DFU port

**Macs only accept the DFU message on one specific USB-C port.** Which one depends on the model; Apple lists them in [Identify the DFU port on Mac](https://support.apple.com/en-us/120694). When the target is a Mac, the app links to this page at the bottom of the window.

**iPads** have a single USB-C port, so use that.

On **this** Mac (the host), any USB-C port works, as long as the cable goes **directly** to the target.

## Mac or iPad?

The app identifies the target automatically:

1. The USB-C port controller reports a product name for the partner device. If it contains "iPad", the target is an iPad; if it contains "Mac", it's a Mac.
2. A normally booted iPad also appears on USB as a device named **iPad**. Macs connected to each other don't appear on USB this way.
3. If neither check gives an answer, the app assumes a Mac.

While a device is in DFU mode, the app keeps showing the type it last saw.

## Keyboard

| Key | Action |
|---|---|
| **Return** | DFU button (main window), or **Open Apple Configurator** (DFU panel) |
| **⌘Q** | Quit |
