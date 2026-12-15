# Erase and Restore

**Erase and Restore** wipes a device that's in DFU or recovery mode, and installs a fresh copy of its operating system. It uses Apple Configurator's restore, so the result is the same as **Restore** in Configurator's own window. DFU Button makes it one button, aimed at the exact device you picked.

<p align="center">
  <img src="https://raw.githubusercontent.com/cmoranhbs/DFU-Button/main/docs/erase-restore.png" width="360" alt="DFU panel with Erase and Restore">
  <img src="https://raw.githubusercontent.com/cmoranhbs/DFU-Button/main/docs/restore-software.png" width="400" alt="Erase and Restore confirmation with the three software choices">
</p>

## What you need

- **[Apple Configurator](https://apps.apple.com/app/id1037126344)** from the Mac App Store. DFU Button uses the `cfgutil` tool inside it, so you don't need to install Configurator's Automation Tools. **Quit the Apple Configurator app** before restoring, because the two can get in each other's way.
- The device **in DFU or recovery mode**, connected to this Mac.
- Either an internet connection (for the latest software from Apple), or an **IPSW file** for the device.

## Steps

1. Put the device into DFU with the **DFU** button. Its row then shows **In DFU mode**. A device that's already in recovery mode can be restored from there.
2. Click **Erase and Restore…**. First, DFU Button checks that Apple Configurator sees **exactly that device**, by matching its ECID. If it doesn't, nothing happens, and the window tells you why. Then it looks up the releases Apple is signing for that model.
3. The confirmation sheet shows the device's model, port and chip. Under **Software**, choose:
   - ***OS*, downloaded by DFU Button** (the default, when the lookup worked): DFU Button downloads the software from Apple before anything is erased. See [below](#when-dfu-button-downloads-the-software).
     - When Apple signs more than one version, as it does for Macs, a **menu** under this choice lists them all, newest first, grouped by major version, e.g. macOS 27, 26, 15. The newest is selected and marked **Latest**. Older versions erase the device the same way.
     - When Apple signs only one, as it usually does for iPads, the version is shown on its own.
     - Each version shows its build and size, or **Downloaded** if it's already in the [download folder](#where-its-kept) from an earlier restore.
   - **Latest *OS* from Apple**: Apple Configurator downloads it during the restore, if it isn't cached (several GB).
   - **An IPSW file on this Mac**: click **Choose IPSW…** and pick the file.
4. Click **Erase and Restore**, and confirm with **Touch ID** (or your password). (Before that, **Cancel** closes the sheet.)
5. A **10-second countdown** starts, and the only button is **Stop**: click it, or press Return or Escape, to change your mind. At zero, the restore starts without another prompt, so you can walk away.
6. If DFU Button is downloading the software, the window shows the download first, then Apple Configurator's progress, step by step. **Keep the cable connected.** See [How long it takes](#how-long-it-takes).
7. When it's done, or if it fails, you get a notification.

## When DFU Button downloads the software

<p align="center"><img src="https://raw.githubusercontent.com/cmoranhbs/DFU-Button/main/docs/download-progress.png" width="360" alt="Downloading iPadOS before the restore"></p>

- **Where the file comes from:** [ipsw.me](https://ipsw.me) lists the releases Apple is still signing for the model, with each file's size and SHA-256 checksum. You choose the version (the newest, by default). DFU Button only downloads files on Apple's own servers (`apple.com` or `cdn-apple.com`), over HTTPS.
- **Dropped connections:** the download resumes where it stopped.
- **Slow connections:** if a connection stays under 2 MB/s for 20 seconds, DFU Button drops it and connects again. In testing, one connection to Apple's servers ran at about 200 KB/s, and a fresh one at about 100 MB/s.
- **Checking:** before the restore, the whole file is checked against its SHA-256 checksum. If it doesn't match, the file is deleted and nothing is erased.
- **Stopping:** **Stop Download** stops it, with nothing erased. The next attempt picks up where it stopped.
- **Where it's kept:** `~/Downloads/DFU Button`, unless you choose another folder. The file stays there for the next device of the same model; **Help → Show Downloaded Software** opens the folder. Delete the files when you no longer need them: a macOS IPSW is about 20–25 GB, an iPadOS one about 10 GB.
- **First use:** macOS may ask whether DFU Button can use your **Downloads** folder, or the folder you chose.

### Where it's kept

<p align="center"><img src="https://raw.githubusercontent.com/cmoranhbs/DFU-Button/main/docs/settings-general.png" width="420" alt="Settings, General tab, with the download folder set to an external disk"></p>

To keep downloads somewhere else, such as an external disk with more room, open **DFU Button → Settings → General** and click **Choose…** under **Downloaded software**. **Show in Finder** opens the folder, and **Use Default** goes back to `~/Downloads/DFU Button`.

- Each download uses the folder that was set when it started. Changing the setting during a download doesn't move it.
- Files already downloaded stay where they are. To keep using them, move them to the new folder: DFU Button finds them there by name, and checks them again before each restore.
- If the folder you chose is missing, for example because its disk isn't connected, the restore stops before anything is erased. DFU Button doesn't create the folder somewhere else.
- **Sleep:** the Mac is kept awake while a download or restore is running.

The checksum catches damaged downloads. What protects you from a tampered file is the restore itself: a device only accepts software that Apple has signed for it.

## How long it takes

Times from testing, on a fast connection:

| Device | Software | Steps Configurator shows | Time |
|---|---|---|---|
| iPad (iPad8,11) | IPSW file on this Mac | Waiting for the device → Installing iPadOS | about 7 min |
| iPad (iPad8,11) | Latest iPadOS from Apple | Waiting for the device → **Downloading** → **Unzipping** → **Installing** iPadOS | about 9 min |
| Mac (Mac14,9, M2 Pro) | macOS IPSW from Mist | Waiting for the device → Installing System | about 12½ min |
| iPad (iPad8,11), from recovery mode | iPadOS 27.2.1, **downloaded by DFU Button** (11 GB) | DFU Button's download and check → Waiting for the device → Installing iPadOS | about 13½ min: 6 min to download (with 7 reconnects), 7 min to install |
| Mac (Mac14,9, M2 Pro), from DFU | macOS 27.2.1, **downloaded by DFU Button** (25.6 GB) | DFU Button's download and check → Waiting for the device → Installing System | about 21 min: 8 min to download, 12½ min to install |
| Mac (Mac14,9, M2 Pro), from DFU, **to an older version** | macOS 26.6.2, picked from the menu, **downloaded by DFU Button** (19.8 GB) | DFU Button's download and check → Waiting for the device → Installing System | about 18 min: 7 min to download, 11 min to install |
| MacBook Pro (Mac17,12, M5 Pro), from DFU | macOS 27.2.1, **downloaded by DFU Button** (20.9 GB) | DFU Button's download and check → Waiting for the device → Installing System | about 18 min: 6½ min to download and check, 11½ min to install |

What the progress bar shows:
- **Downloading:** a real percentage, updated continuously, up to 99%.
- **Unzipping and Installing:** a percentage at first. Then Configurator goes quiet, typically around 50–67%, while it finishes. After 15 seconds without an update, the bar switches to a moving "still working" bar with the **elapsed time**, so a long, silent stretch doesn't look stuck.

Each step starts its own percentage from 0, and the step's name shows under the bar.

When it's done, the device starts up as if new.

## Getting an IPSW file

An IPSW file you already have avoids a download. Since 1.5, DFU Button can also [download the signed IPSW](#when-dfu-button-downloads-the-software) for you.

| Device | Where to get its IPSW |
|---|---|
| **Mac** | [**Mist**](https://github.com/ninxsoft/Mist) (free, open source) downloads macOS IPSW files for Apple silicon Macs. |
| **iPad** | Mist only downloads macOS, so use Apple's IPSW for the iPad's model, e.g. `iPad8,11`. [ipsw.me](https://ipsw.me) lists Apple's own download links. |

Apple only lets you install versions it still **signs**, usually the latest one or two. Apple Configurator refuses an IPSW that's no longer signed, or that's for a different model.

## After the restore

- **Activation Lock stays on.** To set the device up again, you'll need its Apple Account, or your MDM's Activation Lock bypass code. A device in Apple Business Manager re-enrolls in your MDM during setup. With the [Jamf Pro](Jamf-Pro) lookup set up, the DFU panel shows whether Activation Lock is on before you erase, and links to the record that has the bypass code.
- Your MDM doesn't know about the erase until the device checks in again.

## Logs

Every restore writes a log to `~/Library/Logs/DFU Button/Restore <date> at <time>.log`. It has Apple Configurator's full output, including the command, each step and the result. When DFU Button downloads the software, the log also covers the download: each connection, the checksum, and the file used. Open the latest with **Help → Show Restore Log**, or the folder with **Help → Open Logs Folder**. The restore panel also has a **Show Log** button.

## If it goes wrong

| What you see | What to do |
|---|---|
| **"Apple Configurator doesn't see the iPad"** | Quit Apple Configurator if it's open, then try again. Check that the device is still in DFU. |
| **The download is very slow** (Apple Configurator downloading) | Downloads from Apple occasionally land on a slow connection: in one test, about 200 KB/s, against about 100 MB/s on a fresh connection. Choose **downloaded by DFU Button** instead, which reconnects when a connection is slow, or use an IPSW file. |
| **"The download from Apple isn't making progress"** | Six connections in a row added nothing. Check the network, then try again; it resumes where it stopped. |
| **"The download was damaged: its checksum doesn't match Apple's"** | The file was deleted, and nothing was erased. Try again to download it afresh. |
| **"There isn't enough free space to download …"** | Free up space on the disk with the download folder, or [choose a folder](#where-its-kept) on another disk. It needs the rest of the download plus 2 GB. |
| **"The download folder, …, isn't available"** | The folder chosen in **Settings → General** is missing. Connect its disk, or choose another folder. Nothing was erased. |
| **"DFU Button couldn't save to …"** | Allow DFU Button to use the Downloads folder, or the folder you chose: **System Settings → Privacy & Security → Files and Folders**. |
| **No "downloaded by DFU Button" option** | The lookup didn't work: you're offline, ipsw.me didn't answer, or the model isn't listed. The other two options still work. |
| **"Restore failed: …"** | The message comes from Apple Configurator. Open the log (**Show Log**) for the full output. The device usually stays in DFU or recovery, so you can retry. |
| **"Couldn't load IPSW at path: …"** | The file is incomplete, not for this model, or no longer signed. Download it again for the right model. |

## Status

- **Tested:**
  - an iPad (iPad8,11) from a local IPSW, in 1.4;
  - the same iPad with **Latest iPadOS from Apple**, downloaded by Apple Configurator, in 1.4.1;
  - a Mac (Mac14,9, M2 Pro) from a macOS IPSW downloaded with Mist, in 1.4.
- **Tested in 1.5:**
  - the iPad, restored **from recovery mode** with iPadOS **downloaded by DFU Button**. Apple's server was slow at first, and DFU Button reconnected 7 times before it got a fast connection, keeping what it had each time.
  - the MacBook Pro (Mac14,9), restored from DFU mode with macOS **downloaded by DFU Button**;
  - in 1.5.1, the same MacBook Pro restored from macOS 27.2.1 **to an older version, macOS 26.6.2**, picked from the menu;
  - stopping and resuming a download.
