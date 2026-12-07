# Troubleshooting

Messages are listed as they appear in the app, or in Terminal when you run [`dfu-helper`](Command-Line-Helper).

## No Apple device found

> *No Apple device found on any USB-C port. Connect the target Mac's DFU port (or the iPad's USB-C port) with a USB-C cable and try again.*

The status line also reads **No device connected**.

- **Connect directly.** The DFU message is a USB Power Delivery message between the two ends of one cable. A hub, dock or display in between ends that conversation, so the message never reaches the target.
- **Try a different cable.** Some very cheap or damaged cables don't carry the USB-PD signal properly.
- **Wake or charge the target.** A Mac with a completely flat battery may need a few minutes on power first.
- **MagSafe doesn't work.** Only USB-C ports are used.

## More than one device is connected

> *More than one device is connected, so it isn't clear which one to restart.*

`reboot` without a port only acts when it's unambiguous. In the app, select the device; in Terminal, name the port (`reboot Port-USB-C@2`), or disconnect the other devices. If the window shows **Which one?** on a DFU device, DFU Button couldn't link it to a port. Unplug the devices you're not working on.

## Not supported

> *The Studio Display is an accessory, and accessories can't be put into DFU mode.* / *… isn't an Apple Silicon Mac or iPad …*

The device row shows **Not supported**, and the **DFU** button is greyed out. That's intentional: DFU Button only sends the request to Apple Silicon Macs and USB-C iPads. Displays, adapters, docks and non-Apple devices are listed so you can see what's connected, but they're never sent a DFU request. See [Supported devices](Usage#supported-devices).

**Studio Display firmware problems** (a warning icon, or an ellipsis instead of a picture) aren't fixed with DFU. Follow Apple's [Studio Display firmware instructions](https://support.apple.com/display/restore); the app shows this link whenever a Studio Display is connected.

If a **Mac or iPad** shows as not supported, please [open an issue](https://github.com/cmoranhbs/DFU-Button/issues) with the output of this command:

```bash
"/Applications/DFU Button.app/Contents/MacOS/dfu-helper" status
```

## No reply from the connected device

> *No reply from the connected device. Is it an Apple Silicon Mac (on its DFU port) or a USB-C iPad?*

The message reached the target's port controller, but the controller didn't acknowledge it.

- **Mac target on the wrong port.** Only the [DFU port](https://support.apple.com/en-us/120694) accepts the request. Move the cable and try again.
- **The target isn't supported.** Only Apple Silicon Macs and USB-C iPads are supported. Intel Macs (including T2 models), Lightning devices and non-Apple devices aren't.

## Target rejected the request

> *Target rejected the request (reply 0x…).*

The target replied with something other than an acknowledgement. Try again; if it keeps happening, restart the target normally, then retry. Please [open an issue](https://github.com/cmoranhbs/DFU-Button/issues) with the reply code and the target model.

## Could not unlock / enter debug mode on the port controller

> *Could not unlock the USB-C port controller.* / *Could not enter debug mode on the port controller.*

This Mac's own port controller refused the request.
- Unplug the cable, wait a few seconds, and try again.
- Restart this Mac.
- If it still fails after a macOS update, Apple may have changed the private interface. Please open an issue with your macOS version.

## The setup message won't go away

> *One-time setup: allow DFU Button in System Settings → General → Login Items…*

- Make sure **DFU Button** is switched **on** under **Allow in the Background**. The app checks again every 1.5 seconds.
- If you can't find it, choose **DFU Button → Remove Privileged Helper…**, quit, reopen the app, and press **DFU** again. That registers the helper again.
- Managed Macs: your organization's MDM can block or pre-approve background items with a *Service Management – Managed Login Items* payload. Ask your admin to allow bundle ID `io.github.cmoranhbs.DFUButton` and its team ID. To read the team ID, run `codesign -dv "/Applications/DFU Button.app" 2>&1 | grep TeamIdentifier`.

## Couldn't reach the privileged helper

> *Couldn't reach the privileged helper. Check that DFU Button is allowed in System Settings → General → Login Items, then try again.*

- Check the Login Items setting (see above).
- Check that you're running the copy in `/Applications`.
- Check that launchd knows about the helper:

  ```bash
  launchctl print system/io.github.cmoranhbs.DFUButton.daemon | head -20
  ```

- Remove the helper from the menu bar, then press **DFU** to register it again.

## No Touch ID prompt, or it asks for a password

- If Touch ID isn't available (for example, a closed laptop with an external keyboard that has no Touch ID), macOS asks for your account password instead. That's expected.
- **Cancelled** means the prompt was dismissed. Nothing was sent.

## The app asks for an administrator password every time

You're running an **ad-hoc build**, from `./build.sh` without a Developer ID. Those builds can't use the background helper, so they fall back to an administrator prompt. Install the release DMG instead, or see [Building from Source](Building-from-Source#signed-builds).

## Duplicate entries in Login Items

Running the app from more than one location (for example, a development build and `/Applications`) registers one entry for each. Remove the helper from the copy you don't use, then delete that copy. To see what's registered:

```bash
sudo sfltool dumpbtm | grep -B2 -A8 DFUButton
```

Avoid `sfltool resetbtm`: it resets background-item approvals for **every** app on the Mac.

## Erase and Restore problems

See [Erase and Restore → If it goes wrong](Erase-and-Restore#if-it-goes-wrong), which includes the download messages. Every restore writes a log: **Help → Show Restore Log**.

## Jamf Pro lookup problems

See [Jamf Pro → If it goes wrong](Jamf-Pro#if-it-goes-wrong).

## No update banner, or "Couldn't check for updates"

The update check needs to reach `api.github.com`. Check the network, or check by hand on the [Releases](https://github.com/cmoranhbs/DFU-Button/releases) page. To stop the daily check, turn off **Settings → General → Check for updates automatically**.

## Collecting details for a bug report

```bash
"/Applications/DFU Button.app/Contents/MacOS/dfu-helper" detect
```

```bash
sudo "/Applications/DFU Button.app/Contents/MacOS/dfu-helper" status
```

```bash
sw_vers; sysctl -n machdep.cpu.brand_string
```

Include the output, the target model, and the exact message the app shows.
