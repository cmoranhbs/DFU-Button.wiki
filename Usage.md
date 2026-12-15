# Usage

## The main window

DFU Button checks every 1.5 seconds what's attached to this Mac's USB-C ports, and updates the window to match.

The top of the window lists **every device on a USB-C port**, by name, one row each:

| Row | Meaning |
|---|---|
| ⚪ **No device connected** | Nothing on any USB-C port. The text below assumes you're connecting a Mac. |
| 🟢 **MacBook Pro** on Port-USB-C@1 | A supported device. The **DFU** button will restart it in DFU mode. |
| 🟢 **Apple device** on Port-USB-C@1 | A supported Apple device that didn't report a name. It's treated as a Mac. |
| 🟠 **Studio Display** on Port-USB-C@2 · `Not supported` | Connected but **not supported**: displays, adapters, docks and non-Apple devices. The window says why, and it never sends them a DFU request. |
| 🔵 … · `DFU target` | With more than one supported device, the rows are **clickable**. The highlighted one is what the **DFU** button acts on. Click another row to choose it. |
| ✅ … · `In DFU mode` | That device is in DFU mode. Selecting it shows the DFU panel. |
| 🛟 … · `Recovery mode` | That device is in recovery mode. Selecting it shows the [recovery panel](#the-recovery-panel). Hover over the row to see its serial number. |
| ❓ **A device** · `Which one?` | A device is in DFU mode, but DFU Button can't tell which port it's on (see [Exit DFU](#the-dfu-panel)). |

If no supported device is connected, the **DFU** button is greyed out.

### Choosing the device

The request always goes to the **selected device's port**, and the privileged helper checks that port again before sending. It must still be connected and supported, and not already in DFU. By default the window selects:
1. a device that is in DFU or recovery mode,
2. otherwise the device on the first USB-C port.

Your choice sticks until you pick another device or unplug it.

<p align="center"><img src="https://raw.githubusercontent.com/cmoranhbs/DFU-Button/main/docs/main-window.png" width="380" alt="Main window"></p>

### Restarting a device in DFU mode

1. Connect the target (see [Finding the DFU port](#finding-the-dfu-port)).
2. Wait for the green dot.
3. Click the big **DFU** button, or press **Return**.
4. Confirm with **Touch ID** (or click **Use Password…**).
5. The target restarts straight into DFU mode: its screen stays dark. A few seconds later the window switches to the **DFU panel**.

## The DFU panel

<p align="center"><img src="https://raw.githubusercontent.com/cmoranhbs/DFU-Button/main/docs/dfu-panel.png" width="380" alt="DFU panel"></p>

When the selected device is in DFU mode (USB ID `05AC:1227`, "Apple Mobile Device (DFU Mode)", or `05AC:1881`, "Debug USB", on newer Macs such as the M5 Pro MacBook Pro), the window offers three options:

- **Open Apple Configurator**: launches Apple Configurator, where the device shows up as **DFU**. There you can **Revive** it (reinstall firmware, keep data) or **Restore** it (erase and reinstall). If Apple Configurator isn't installed, this button reads **Get Apple Configurator** and opens the Mac App Store.
- **Exit DFU and Restart the iPad** (or Mac): sends the reboot message to **that device's port only**, so it starts up normally. Other connected devices aren't touched. This also asks for Touch ID.
- **Erase and Restore…**: wipes the device and installs a fresh OS, from Apple or an IPSW file, after Touch ID and a 10-second countdown. It needs Apple Configurator. See [Erase and Restore](Erase-and-Restore).

DFU Button links a DFU device to its USB-C port through macOS's USB controller, so it knows exactly which device to restart. If that link can't be made and more than one device is connected, the row reads **Which one?** and **Exit DFU** is disabled. Unplug the devices you're not working on, and it becomes available.

Hover over the row to see the chip ID from the device's DFU USB serial number, for example `chip 8027` for A12X/A12Z, `chip 8103` for M1 or `chip 8112` for M2. Macs that show Debug USB don't report it there, so DFU Button looks it up by model (e.g. `chip 6050` for the M5 Pro MacBook Pro).

If you've set up [Jamf Pro](Jamf-Pro), a card under the buttons shows the device's Jamf Pro record: name, serial number, model, enrollment and Activation Lock status, with an **Open Record** link.

## The recovery panel

<p align="center"><img src="https://raw.githubusercontent.com/cmoranhbs/DFU-Button/main/docs/recovery-panel.png" width="380" alt="Recovery panel"></p>

A device in **recovery mode** shows up on USB as "Apple Mobile Device (Recovery Mode)", USB ID `05AC:1280` to `05AC:1283`. A device ends up there after an update fails, or when you put it there yourself. When it's selected, the window offers:

- **Open Apple Configurator**, as in the DFU panel.
- **Restart**: sends the reboot message to that device's port. If its software is damaged, it may come straight back to recovery mode; then erase and restore it.
- **DFU Mode**: restarts it in DFU mode, for when Configurator needs DFU rather than recovery.
- **Erase and Restore…**: the same as from DFU. See [Erase and Restore](Erase-and-Restore).

**Restart** and **DFU Mode** ask for Touch ID, like the DFU button. Recovery mode reports the device's serial number, so the [Jamf Pro](Jamf-Pro) lookup can find Macs by serial number.

Tested in 1.5 on an iPad Pro (A12X/A12Z) in recovery mode: DFU Button detected it, with its serial number, on the right port. **DFU Mode** took it to DFU mode, and **Restart** started it up normally. The recovery panel hasn't been tested with a Mac yet.

## Settings and updates

**DFU Button → Settings…** (⌘,) has two tabs:
- **General:**
  - **Check for updates automatically**. When this is on, DFU Button asks GitHub once a day whether there's a newer release. If there is, a banner appears at the top of the window, with a link to the release. **Check Now**, or **DFU Button → Check for Updates…**, checks straight away.
  - **Downloaded software**: where DFU Button keeps the software it [downloads](Erase-and-Restore#where-its-kept) for Erase and Restore. The default is `~/Downloads/DFU Button`. **Choose…** picks another folder, **Show in Finder** opens it, and **Use Default** goes back.
- **Jamf Pro:** the server and API client for the [Jamf Pro](Jamf-Pro) lookup.

After a restore finishes or fails, DFU Button posts a **notification**, so you can leave it running in the background. macOS asks once whether to allow notifications.

## Supported devices

| Device | DFU Button |
|---|---|
| **Mac with Apple silicon** (any M-series model, including MacBook Neo) | ✅ Supported, using its [DFU port](#finding-the-dfu-port) |
| **iPad with USB-C** | ✅ Supported, tested on iPad Pro (A12X/A12Z) |
| **Mac with Intel and T2 chip** | ❌ Not supported. It has a DFU port, but needs Apple Configurator's manual key sequence. |
| **Studio Display** | ❌ Not supported. Listed as *Not supported*, and the window links to Apple's [Studio Display firmware instructions](https://support.apple.com/display/restore). |
| **Pro Display XDR, adapters, docks, hubs** | ❌ Not supported. Listed as *Not supported* in the window. |
| **Non-Apple devices** | ❌ Not supported |

The app decides from what each device reports about itself. Supported devices speak Apple's USB-C protocol **and** can act as a USB host. Displays, adapters and docks are USB devices only.

## Finding the DFU port

**Macs only accept the DFU message on one specific USB-C port.** Plug the cable into the target Mac's DFU port, listed below. Only a Mac with Apple silicon or the Apple T2 Security Chip has one, and it looks the same as the other USB-C ports.

| Mac | DFU port |
|---|---|
| **MacBook Neo** (all models) | Leftmost USB-C port, facing the left side |
| **MacBook Pro 14-inch with M4, M5 or M6** (not Pro or Max) | Rightmost USB-C port, facing the left side |
| **MacBook Pro**, all other Apple silicon models | Leftmost USB-C port, facing the left side |
| **MacBook Pro** with T2 chip | Rightmost USB-C port, facing the left side |
| **MacBook Air**, Apple silicon, introduced 2025 or later | Rightmost USB-C port, facing the left side |
| **MacBook Air**, earlier Apple silicon models | Leftmost USB-C port, facing the left side |
| **MacBook Air** with T2 chip | Rightmost USB-C port, facing the left side |
| **iMac** (all models) | Rightmost USB-C port, facing the back |
| **Mac mini**, Apple silicon, introduced 2025 or later | Middle USB-C port, facing the back |
| **Mac mini**, earlier Apple silicon models | Leftmost USB-C port, facing the back |
| **Mac mini** with T2 chip | Rightmost USB-C port, facing the back |
| **Mac Studio** (all models) | Rightmost USB-C port, facing the back |
| **Mac Pro**, tower | On top, the USB-C port farthest from the power button |
| **Mac Pro**, rack | On the front, the USB-C port closest to the power button |

Source: Apple, [How to identify the DFU port on Mac](https://support.apple.com/en-us/120694), last checked December 2026. Apple updates this page when new Macs ship, so check it for models newer than this table. The app's **Which port is the DFU port?** link opens it.

**iPads** have a single USB-C port, so use that.

On **this** Mac (the host), any USB-C port works, as long as the cable goes **directly** to the target. No hub, dock or display in between.

## Mac or iPad?

The app identifies the target automatically:

1. The device's name comes from the USB-C port controller, its USB connection (an iPad shows up as "iPad", a starting Mac as "Macintosh"), or the Thunderbolt layer. If the name contains "iPad", it's an iPad; if it contains "Mac", it's a Mac. A device that doesn't report a name shows as "Apple device". The app remembers each port's name, so a device keeps it while in DFU.
2. A normally booted iPad also appears on USB as a device named **iPad**. Macs connected to each other don't appear on USB this way.
3. If neither check gives an answer, the app assumes a Mac.

While a device is in DFU mode, the app keeps showing the type it last saw.

## Keyboard

| Key | Action |
|---|---|
| **Return** | DFU button (main window), or **Open Apple Configurator** (DFU and recovery panels) |
| **⌘,** | Settings |
| **⌘Q** | Quit |
