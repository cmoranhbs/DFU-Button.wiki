# Installation

## Requirements

| | |
|---|---|
| **This Mac (host)** | Apple Silicon (M-series), macOS 14 Sonoma or later. Intel Macs are not supported. |
| **Target** | An Apple Silicon Mac, or an iPad with a USB-C port |
| **Cable** | Any USB-C cable. A USB 2.0 charge cable is enough; Thunderbolt cables work too. Connect **directly**, with no hub or dock in between (see [Troubleshooting](Troubleshooting#no-apple-device-found)). |
| **Account** | A user who can approve background items (an administrator) |
| **Recommended** | [Apple Configurator](https://apps.apple.com/app/id1037126344) from the Mac App Store, to revive or restore the device once it's in DFU mode |

## Install

1. Download `DFU-Button-<version>.dmg` from the [latest release](https://github.com/cmoranhbs/DFU-Button/releases/latest).
2. Open the DMG and drag **DFU Button** onto the **Applications** shortcut.
3. Eject the DMG and launch **DFU Button** from Applications.

The app and the DMG are signed with a Developer ID, **notarized by Apple** and **stapled**, so Gatekeeper opens them without warnings, even offline.

Install it in `/Applications` and run it from there. The background helper is registered to the app's location. If you run copies from several places, each one registers its own entry.

## One-time helper approval

The hardware can only be driven as root, so DFU Button includes a small privileged helper. It is registered with macOS's standard background-item mechanism (`SMAppService`).

1. Press **DFU** for the first time.
2. macOS shows a *Background Items Added* notification, and DFU Button opens **System Settings → General → Login Items & Extensions**.
3. Under **Allow in the Background**, switch on **DFU Button**. macOS confirms this with Touch ID or your password.
4. Go back to DFU Button. The setup message clears within a couple of seconds. Press **DFU** again.

From then on, each press only asks for **Touch ID**, with your account password as the fallback.

> The helper does **not** run all the time. `launchd` starts it when the app sends a request, and it exits after 20 seconds of inactivity.

## Updating

Download the new DMG and drag the new app over the old one in Applications, choosing **Replace**. The helper approval normally carries over, because it's tied to the app's bundle ID and signing team. If the app shows the one-time setup message again, switch DFU Button back on in **Login Items & Extensions**.

## Uninstalling

1. In DFU Button, choose **DFU Button → Remove Privileged Helper…** from the menu bar, and confirm.
2. Quit the app and move `/Applications/DFU Button.app` to the Trash.

If you already deleted the app without removing the helper, switch off or remove its entry in **Login Items & Extensions**. macOS also drops entries for apps that no longer exist over time.

To check what macOS has registered, run this (it needs an administrator password):

```bash
sudo sfltool dumpbtm | grep -B2 -A8 DFUButton
```
