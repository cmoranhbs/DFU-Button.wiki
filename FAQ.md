# FAQ

**What is DFU mode?**
Device Firmware Update mode is the lowest-level recovery state of an Apple Silicon Mac or iPad. The device's boot ROM waits for a host to send it firmware. Apple Configurator uses it to **revive** (reinstall firmware, keeping data) or **restore** (erase and reinstall) a device that won't boot or is stuck.

**Why not just use the key combination?**
On a Mac, entering DFU by hand means holding a specific set of keys for a precise number of seconds, and it differs between laptops and desktops. DFU Button sends the same request electronically, so it works the first time.

**Does it erase anything?**
Not unless you ask it to. Entering DFU mode changes nothing on the device. **Erase and Restore…** does wipe it, but only after Touch ID and then a 10-second countdown, which you can stop. See [Erase and Restore](Erase-and-Restore).

**Is Erase and Restore the same as a remote wipe from my MDM?**
No. An MDM wipe is sent over the network, and the device erases itself. Erase and Restore needs the device cabled to this Mac and in DFU, and it reinstalls the OS too, so it also works on a device that won't start up. Activation Lock stays on either way.

**Can I get the device out of DFU without restoring it?**
Yes. Click **Exit DFU and Restart**. You can also do it by hand. On a Mac, hold the power button for about 10 seconds, then press it again to start up. On an iPad, press and release **Volume Up**, then **Volume Down**, then hold the **top button** until the Apple logo appears.

**Does it work with Intel Macs?**
No. The host has to be an Apple Silicon Mac, and Intel targets (including T2 Macs) aren't supported.

**What about the Studio Display or Pro Display XDR?**
They're not supported. The app lists them by name, marks them **Not supported**, and never sends them a DFU request. Apple doesn't document a DFU-and-Configurator restore for displays. A Studio Display recovers its firmware in its own way, and when one is connected the app links to Apple's instructions: [If an error occurred while updating your Apple Studio Display](https://support.apple.com/display/restore).

**Which iPads work?**
iPads with a USB-C port. It has been tested on an iPad Pro (A12X/A12Z). Newer USB-C iPads use the same mechanism and are expected to work.

**Do I need Apple Configurator?**
Only for what comes after DFU (revive/restore). DFU Button itself only gets the device into, or out of, DFU mode.

**Does it need an internet connection?**
Not to enter or leave DFU mode. Erase and Restore needs one to download the software, unless you use an IPSW file.

**What about recovery mode?**
DFU Button recognizes a device in recovery mode, and offers **Restart**, **DFU Mode** and **Erase and Restore…** for it. See [The recovery panel](Usage#the-recovery-panel).

**Can it show the Activation Lock bypass code from Jamf Pro?**
It shows whether Activation Lock is on, and links to the device's record in Jamf Pro, which shows the bypass code. Jamf Pro's API doesn't return bypass codes. See [Jamf Pro](Jamf-Pro).

**Why does it need a background helper?**
Talking to the USB-C port controller requires root. A helper approved once by you, then confirmed with Touch ID on each press, is the macOS-native way to do that. It's safer and less intrusive than asking for an administrator password every time. See [Security](Security).

**Is the helper always running?**
No. `launchd` starts it on demand, and it quits after 20 seconds of inactivity.

**Is my data sent anywhere?**
No, nothing is sent to the developer, and there is no analytics. DFU Button only connects to:
- **GitHub**, once a day, to check for a new release. Turn this off in **Settings → General**.
- **ipsw.me and Apple**, when you choose to have DFU Button download the software for a restore. The device's model identifier, such as `iPad8,11`, is sent to ipsw.me.
- **Your Jamf Pro server**, if you set it up. The device's UDID or serial number is sent to it.

**What license is it under?**
MIT, except `helper/dfu-helper.c`, which is adapted from [macvdmtool](https://github.com/AsahiLinux/macvdmtool) and is Apache-2.0. Both license texts are in the DMG's **Licenses** folder, and inside the app at `Contents/Resources`.

**How do I uninstall it?**
See [Uninstalling](Uninstalling). It has a one-line Terminal command.

**Can I script it?**
Yes. See [Command-Line Helper](Command-Line-Helper).
