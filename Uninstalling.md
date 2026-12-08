# Uninstalling

## Quick uninstall (Terminal)

Paste this into Terminal. It asks for your administrator password once.

```bash
osascript -e 'quit app "DFU Button"' 2>/dev/null; sudo launchctl bootout system/io.github.cmoranhbs.DFUButton.daemon 2>/dev/null; sudo rm -rf "/Applications/DFU Button.app"; defaults delete io.github.cmoranhbs.DFUButton 2>/dev/null; rm -rf ~/Library/Logs/"DFU Button" ~/Downloads/"DFU Button"; security delete-generic-password -s io.github.cmoranhbs.DFUButton.JamfPro >/dev/null 2>&1; echo "DFU Button removed."
```

| Step | What it removes |
|---|---|
| `osascript -e 'quit app "DFU Button"'` | Quits the app if it's open |
| `sudo launchctl bootout system/io.github.cmoranhbs.DFUButton.daemon` | Stops and unloads the privileged helper |
| `sudo rm -rf "/Applications/DFU Button.app"` | Deletes the app, including the helper inside it. This is **permanent**, not moved to the Trash. |
| `defaults delete io.github.cmoranhbs.DFUButton` | Deletes its preferences: the window position, whether you've seen the setup checklist, the update-check setting, the download folder setting, and the Jamf Pro server and client ID. |
| `rm -rf ~/Library/Logs/"DFU Button" ~/Downloads/"DFU Button"` | Deletes the [restore logs](Erase-and-Restore#logs), and the IPSW files DFU Button [downloaded](Erase-and-Restore#when-dfu-button-downloads-the-software). These can be many GB. Leave out `~/Downloads/"DFU Button"` to keep them. If you [chose another download folder](Erase-and-Restore#where-its-kept), this doesn't touch it: delete its IPSW files yourself. |
| `security delete-generic-password -s io.github.cmoranhbs.DFUButton.JamfPro` | Deletes the [Jamf Pro](Jamf-Pro) client secret from your login keychain, if you saved one |

That's everything. DFU Button doesn't install anything else: no files in `/Library`, no kernel extensions. Outside the app bundle, it only keeps its preferences, logs, downloaded software and keychain item.

## Recommended: remove the helper from the app first

If the app is still installed, do this **before** running the command above. It's the cleanest way to remove the helper's entry from Login Items:

1. Open **DFU Button**.
2. Choose **DFU Button → Remove Privileged Helper…** from the menu bar, then click **Remove**.
3. Quit, then run the [quick uninstall](#quick-uninstall-terminal) command, or drag the app to the Trash and empty it.

## The Login Items entry

If you delete the app **without** removing the helper first, **System Settings → General → Login Items & Extensions** may still list **DFU Button** for a while. That leftover is harmless. With the app deleted, its helper's executable is gone too, so it can't run. macOS removes such entries on its own over time.

To check what's still registered (it needs your administrator password; no output means nothing is left):

```bash
sudo sfltool dumpbtm | grep -B2 -A8 "io.github.cmoranhbs.DFUButton"
```

> Avoid `sfltool resetbtm`. It removes **every** app's background items and login items, not just DFU Button's, and you'd have to approve them all again.

## Reinstalling later

Download the DMG again from [Releases](https://github.com/cmoranhbs/DFU-Button/releases/latest). On your first press of **DFU**, macOS asks you to approve the helper again.
