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
2. Open the DMG and drag **DFU Button** onto the **Applications** shortcut. The DMG's **Licenses** folder has the license texts; you don't need to copy it anywhere.
3. Eject the DMG and launch **DFU Button** from Applications.

The app and the DMG are signed with a Developer ID, **notarized by Apple** and **stapled**, so Gatekeeper opens them without warnings, even offline.

Install it in `/Applications` and run it from there. The background helper is registered to the app's location. If you run copies from several places, each one registers its own entry.

## Setup checklist

On first launch, DFU Button shows a **setup checklist** with a button to fix each item:
- **This Mac:** Apple silicon, macOS 14 or later.
- **Installed in Applications:** so the helper is registered in one place.
- **Privileged helper:** set up and allowed (see below).
- **Apple Configurator:** optional, needed for [Erase and Restore](Erase-and-Restore).
- **Touch ID:** optional, your password works too.

It re-checks every 2 seconds while it's open. It appears again on a later launch if something required is missing, and you can reopen it from **Help → Setup Checklist**.

## One-time helper approval

The hardware can only be driven as root, so DFU Button includes a small privileged helper. It is registered with macOS's standard background-item mechanism (`SMAppService`).

1. Press **DFU** for the first time.
2. macOS shows a *Background Items Added* notification, and DFU Button opens **System Settings → General → Login Items & Extensions**.
3. Under **Allow in the Background**, switch on **DFU Button**. macOS confirms this with Touch ID or your password.
4. Go back to DFU Button. The setup message clears within a couple of seconds. Press **DFU** again.

From then on, each press only asks for **Touch ID**, with your account password as the fallback.

> The helper does **not** run all the time. `launchd` starts it when the app sends a request, and it exits after 20 seconds of inactivity.

## Updating

DFU Button checks GitHub once a day for a new release. When there is one, a banner at the top of the window links to it. You can also choose **DFU Button → Check for Updates…**, or turn the daily check off in **Settings → General**. It only tells you about updates; it doesn't install them.

To update, download the new DMG and drag the new app over the old one in Applications, choosing **Replace**. The helper approval normally carries over, because it's tied to the app's bundle ID and signing team. If the app shows the one-time setup message again, switch DFU Button back on in **Login Items & Extensions**.

## Uninstalling

See [Uninstalling](Uninstalling). It has a copy-paste Terminal command, plus how to remove the helper from Login Items cleanly.
