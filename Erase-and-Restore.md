# Erase and Restore

**Erase and Restore** wipes a device that's in DFU mode, and installs a fresh copy of its operating system. It uses Apple Configurator's restore, so the result is the same as **Restore** in Configurator's own window. DFU Button makes it one button, aimed at the exact device you picked.

<p align="center">
  <img src="https://raw.githubusercontent.com/cmoranhbs/DFU-Button/main/docs/erase-restore.png" width="360" alt="DFU panel with Erase and Restore">
  <img src="https://raw.githubusercontent.com/cmoranhbs/DFU-Button/main/docs/restore-countdown.png" width="400" alt="Erase and Restore confirmation counting down">
</p>

## What you need

- **[Apple Configurator](https://apps.apple.com/app/id1037126344)** from the Mac App Store. DFU Button uses the `cfgutil` tool inside it, so you don't need to install Configurator's Automation Tools. **Quit the Apple Configurator app** before restoring, because the two can get in each other's way.
- The device **in DFU mode**, connected to this Mac.
- Either an internet connection (for the latest software from Apple), or an **IPSW file** for the device.

## Steps

1. Put the device into DFU with the **DFU** button. Its row then shows **In DFU mode**.
2. Click **Erase and Restore…**. First, DFU Button checks that Apple Configurator sees **exactly that device**, by matching its ECID. If it doesn't, nothing happens, and the window tells you why.
3. The confirmation sheet shows the device's model, port and chip. Under **Software**, choose:
   - **Latest *OS* from Apple**: Apple Configurator downloads it first if it isn't cached (several GB).
   - **An IPSW file on this Mac**: click **Choose IPSW…** and pick the file.
4. Click **Erase and Restore**. A **10-second countdown** starts, and the only button is **Stop**: click it, or press Return or Escape, to change your mind. (Before the countdown, **Cancel** closes the sheet.)
5. At zero, confirm with **Touch ID** (or your password).
6. The window shows Apple Configurator's progress, step by step. **Keep the cable connected.** See [How long it takes](#how-long-it-takes).

## How long it takes

Times from testing, on a fast connection:

| Device | Software | Steps Configurator shows | Time |
|---|---|---|---|
| iPad (iPad8,11) | IPSW file on this Mac | Waiting for the device → Installing iPadOS | about 7 min |
| iPad (iPad8,11) | Latest iPadOS from Apple | Waiting for the device → **Downloading** → **Unzipping** → **Installing** iPadOS | about 9 min |
| Mac (Mac14,9, M2 Pro) | macOS IPSW from Mist | Waiting for the device → Installing System | about 12½ min |

What the progress bar shows:
- **Downloading:** a real percentage, updated continuously, up to 99%.
- **Unzipping and Installing:** a percentage at first. Then Configurator goes quiet, typically around 50–67%, while it finishes. After 15 seconds without an update, the bar switches to a moving "still working" bar with the **elapsed time**, so a long, silent stretch doesn't look stuck.

Each step starts its own percentage from 0, and the step's name shows under the bar.

When it's done, the device starts up as if new.

## Getting an IPSW file

An IPSW avoids the download during the restore, and it's the way to go on a slow connection.

| Device | Where to get its IPSW |
|---|---|
| **Mac** | [**Mist**](https://github.com/ninxsoft/Mist) (free, open source) downloads macOS IPSW files for Apple silicon Macs. |
| **iPad** | Mist only downloads macOS, so use Apple's IPSW for the iPad's model, e.g. `iPad8,11`. [ipsw.me](https://ipsw.me) lists Apple's own download links. |

Apple only lets you install versions it still **signs**, usually the latest one or two. Apple Configurator refuses an IPSW that's no longer signed, or that's for a different model.

## After the restore

- **Activation Lock stays on.** To set the device up again, you'll need its Apple Account, or your MDM's Activation Lock bypass code. A device in Apple Business Manager re-enrolls in your MDM during setup.
- Your MDM doesn't know about the erase until the device checks in again.

## Logs

Every restore writes Apple Configurator's full output to `~/Library/Logs/DFU Button/Restore <date> at <time>.log`, including the command, each step, and the result. Open the latest with **Help → Show Restore Log**, or the folder with **Help → Open Logs Folder**. The restore panel also has a **Show Log** button.

## If it goes wrong

| What you see | What to do |
|---|---|
| **"Apple Configurator doesn't see the iPad"** | Quit Apple Configurator if it's open, then try again. Check that the device is still in DFU. |
| **The download is very slow** | Downloads from Apple occasionally land on a slow connection: in one test, about 200 KB/s, against about 100 MB/s on a fresh connection. A fresh attempt usually gets a fast connection; for a reliable result, use an IPSW file. |
| **"Restore failed: …"** | The message comes from Apple Configurator. Open the log (**Show Log**) for the full output. The device usually stays in DFU or recovery, so you can retry. |
| **"Couldn't load IPSW at path: …"** | The file is incomplete, not for this model, or no longer signed. Download it again for the right model. |

## Status

- **Tested:**
  - an iPad (iPad8,11) from a local IPSW, in 1.4;
  - the same iPad with **Latest iPadOS from Apple**, downloaded by Apple Configurator, in 1.4.1;
  - a Mac (Mac14,9, M2 Pro) from a macOS IPSW downloaded with Mist, in 1.4.
