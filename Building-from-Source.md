# Building from Source

You only need the **Xcode Command Line Tools** (`xcode-select --install`). A full Xcode install isn't required to build. It is used for notarization (see [Releasing](Releasing)).

```bash
git clone https://github.com/cmoranhbs/DFU-Button.git
```

```bash
cd DFU-Button && ./build.sh
```

```bash
open "build/DFU Button.app"
```

## Build settings

`build.sh` reads these environment variables:

| Variable | Default | Meaning |
|---|---|---|
| `SIGN_IDENTITY` | `-` (ad-hoc) | Code-signing identity, e.g. `Developer ID Application: Name (TEAMID)` |
| `BUNDLE_ID` | `local.dfubutton` | App bundle ID. The helper becomes `<id>.helper` and the daemon `<id>.daemon`. |
| `VERSION` | `1.3.1` | `CFBundleShortVersionString` and `CFBundleVersion` |
| `TEAM_ID` | from `SIGN_IDENTITY` | Override, for compile-testing the daemon without a certificate |

### Ad-hoc builds

With no `SIGN_IDENTITY`, the build:
- is signed ad-hoc and runs on the Mac that built it,
- has **no daemon**, because `SMAppService` needs a Developer ID team,
- falls back to the [hardened admin-password prompt](Security#ad-hoc-builds-no-developer-id).

### Signed builds

```bash
SIGN_IDENTITY="Developer ID Application: Your Name (TEAMID)" BUNDLE_ID=com.example.dfubutton ./build.sh
```

The team ID is taken from the identity name. It's built into both code-signing requirements, and the daemon and its launchd plist are included in the app. Use your **own** `BUNDLE_ID` for your own builds.

## Project layout

| Path | Contents |
|---|---|
| `App/DFUButtonApp.swift` | The whole SwiftUI app: UI, device detection, XPC client, Touch ID, `SMAppService` registration, ad-hoc fallback |
| `App/AppIcon.icns` | App icon (generated) |
| `helper/dfu-helper.c` | Port-controller and VDM code (Apache-2.0, adapted from macvdmtool). Builds the CLI, or links into the daemon with `-DDFU_HELPER_NO_MAIN`. |
| `helper/dfu-helper.h` | `dfu_helper_run()` API, used by the daemon |
| `helper/dfu-daemon.c` | Root XPC daemon (MIT) |
| `tools/make-icon.swift` | Renders `App/AppIcon.icns` and `docs/icon.png` |
| `build.sh` | Builds and signs `build/DFU Button.app` |
| `release.sh` | Signs, notarizes and staples the app and DMG (see [Releasing](Releasing)) |
| `LICENSE`, `helper/LICENSE-APACHE-2.0` | MIT for the project, Apache-2.0 for `helper/dfu-helper.c`. `build.sh` copies both into the app's `Contents/Resources`, and `release.sh` adds them to the DMG's **Licenses** folder. |
| `docs/` | README images |

Generated during the build (and ignored by git): `build/gen/BuildConfig.swift` (helper hash, team ID, daemon label) and `build/gen/daemon-config.h` (daemon label, client requirement).

## Regenerating the icon

```bash
swift tools/make-icon.swift
```

## Screenshots for documentation

Launch with a defaults override to show the DFU panel without a device in DFU mode:

```bash
open "build/DFU Button.app" --args -PreviewDFUPanel YES
```
