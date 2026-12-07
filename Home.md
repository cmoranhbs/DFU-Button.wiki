<p align="center"><img src="https://raw.githubusercontent.com/cmoranhbs/DFU-Button/main/docs/icon.png" width="112" alt="DFU Button icon"></p>

# DFU Button

**DFU Button** is a one-button macOS app. It restarts a USB-C-connected **Apple Silicon Mac** or **USB-C iPad** in **DFU (Device Firmware Update) mode**, ready for Apple Configurator to revive or restore it. You don't need key combinations, a stopwatch or a second person.

<p align="center">
  <img src="https://raw.githubusercontent.com/cmoranhbs/DFU-Button/main/docs/main-window.png" width="380" alt="Main window with a Mac connected">
  <img src="https://raw.githubusercontent.com/cmoranhbs/DFU-Button/main/docs/dfu-panel.png" width="380" alt="DFU panel">
</p>

## Quick start

1. [Download the latest DMG](https://github.com/cmoranhbs/DFU-Button/releases/latest) and drag **DFU Button** to **Applications**.
2. Connect the target with a USB-C cable. For a Mac, use its [DFU port](Usage#finding-the-dfu-port).
3. Press **DFU** and confirm with Touch ID. The first time only, allow the helper in **System Settings → General → Login Items & Extensions**.
4. When the window shows **IN DFU**, click **Open Apple Configurator**, or **Erase and Restore…** to wipe it and install a fresh OS.

## Pages

| Page | What's in it |
|---|---|
| [Installation](Installation) | Requirements, installing, the one-time helper approval, updating |
| [Uninstalling](Uninstalling) | Copy-paste Terminal command, removing the helper, leftover Login Items |
| [Usage](Usage) | Every window state, finding the DFU port, leaving DFU, Mac vs iPad |
| [Erase and Restore](Erase-and-Restore) | Wiping a device in DFU and installing a fresh OS, IPSW files, logs |
| [Troubleshooting](Troubleshooting) | Each error message and how to fix it |
| [FAQ](FAQ) | Short answers to common questions |
| [How It Works](How-It-Works) | USB-PD vendor messages, the port controller, device detection |
| [Security](Security) | The privileged helper, code-signing checks, Touch ID, threat model |
| [Command-Line Helper](Command-Line-Helper) | Using `dfu-helper` from Terminal or scripts |
| [Building from Source](Building-from-Source) | `build.sh`, build settings, project layout |
| [Releasing](Releasing) | Developer ID certificate, notarization, `release.sh`, GitHub releases |

## Status

- **Host:** Apple Silicon Mac, macOS 14 or later. Developed and tested on macOS 27.
- **Targets tested:** Apple Silicon Macs and a USB-C iPad Pro (A12X/A12Z).
- It relies on a **private Apple interface**, the same one [macvdmtool](https://github.com/AsahiLinux/macvdmtool) uses, so a future macOS update could break it.
- **Current version:** [1.4.1](https://github.com/cmoranhbs/DFU-Button/releases/latest). 1.4 added [Erase and Restore](Erase-and-Restore), using Apple Configurator, and a setup checklist on first launch. 1.4.1 makes restore progress clearer and simplifies the countdown.

## License

DFU Button is MIT-licensed, except `helper/dfu-helper.c`, which is adapted from macvdmtool and ThunderboltPatcher and stays under Apache-2.0. Both license texts come with the download, in the DMG's **Licenses** folder and inside the app at `DFU Button.app/Contents/Resources`.

DFU Button is not affiliated with Apple.
