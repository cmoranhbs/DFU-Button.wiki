# Security

DFU Button needs root to talk to the USB-C port controller. This page explains how that access is limited.

## Release builds (Developer ID)

### The privileged helper

- `dfu-daemon` lives inside the app at `Contents/MacOS/dfu-daemon`, with its launchd property list at `Contents/Library/LaunchDaemons/io.github.cmoranhbs.DFUButton.daemon.plist`.
- The app registers it with `SMAppService.daemon(plistName:)`. macOS requires your **one-time approval** in **Login Items & Extensions**, and lists it there so you can switch it off at any time.
- `launchd` starts it **on demand** when the app connects to its Mach service. It exits after **20 seconds** of inactivity.
- It accepts exactly two requests, `{"command": "dfu"}` and `{"command": "reboot"}`, each with an optional `"port"`. The port name must be under 64 characters, made of letters, digits, space, `-`, `@` and `.`, and the helper checks it against the ports that exist. Anything else gets `Unsupported request` or `Invalid port name`.
- The hardware code is **linked into the daemon**, so it never runs another executable, script or shell.
- It reads only the IOKit registry and its own port controller. It has no files or settings of its own, and makes no network connections.

### Mutual code-signing checks

Both ends of the XPC connection verify the other's code signature before any message is processed:

| Side | Requirement |
|---|---|
| Daemon checks the app | `anchor apple generic and identifier "io.github.cmoranhbs.DFUButton" and certificate leaf[subject.OU] = "<team>"` |
| App checks the daemon | `anchor apple generic and identifier "io.github.cmoranhbs.DFUButton.daemon" and certificate leaf[subject.OU] = "<team>"` |

Requirements are enforced with `xpc_connection_set_peer_code_signing_requirement`. A process that isn't DFU Button, signed by the same Developer ID team, is disconnected before it can send a request. All binaries use the **hardened runtime**, which blocks library injection (`DYLD_*`) and debugging by other processes.

### User presence

Before each **DFU** or **Exit DFU** request, the app asks for **Touch ID**, with your account password as the fallback. It uses `LAContext.evaluatePolicy(.deviceOwnerAuthentication)`, which shows the standard macOS sheet. If you cancel, nothing is sent.

### Distribution

The app and the DMG are signed with a Developer ID, notarized by Apple (malware-scanned, with tickets registered), and stapled. You can verify a download yourself:

```bash
spctl -a -vv "/Applications/DFU Button.app"
```

```bash
codesign -dv --verbose=2 "/Applications/DFU Button.app" 2>&1 | grep -E "Authority|TeamIdentifier"
```

Each release lists the DMG's SHA-256.

### Erase and Restore

Erase and Restore runs Apple Configurator's `cfgutil` as **you**, not as root, so it doesn't use the privileged helper. Before it erases anything, it:
- checks that Apple Configurator sees the exact device (by ECID) you selected;
- asks for **Touch ID** (or your password);
- then shows a **10-second countdown** you can stop. At zero, the restore starts.

`cfgutil` is run from inside the installed Apple Configurator app, with the ECID and IPSW path passed as separate arguments, not through a shell.

When DFU Button downloads the software itself:
- It only downloads from Apple's servers (`apple.com`, `cdn-apple.com`), over HTTPS. A release listed on ipsw.me with any other address is ignored.
- It checks the file's SHA-256 before anything is erased.
- The real protection against a tampered file is Apple's: a device only installs software that Apple signs for it, at restore time.
- `curl` runs as you, with its arguments passed directly, not through a shell.

### Jamf Pro

- The client secret is stored in your **login keychain**. The server address and client ID are stored in preferences. The access token lives in memory only.
- Only HTTPS servers are accepted.
- DFU Button only reads. Give its API client the **Read Mobile Devices** and **Read Computers** privileges and nothing else.

### Network connections

The privileged helper never connects to the network. The app connects only to GitHub (the update check, which you can turn off), ipsw.me and Apple (software downloads you choose), and your Jamf Pro server (if set up).

## Ad-hoc builds (no Developer ID)

`SMAppService` daemons need a Developer ID team, so a plain `./build.sh` build falls back to the AppleScript administrator prompt (`do shell script … with administrator privileges`). That path is hardened too:

- **No in-place root execution.** `build.sh` pins the SHA-256 of the signed `dfu-helper` into the app binary. On each run, the root shell copies the helper into a new root-owned `0700` directory, using regular files only (no symlinks), size-capped. It hashes the copy with `openssl` and runs the copy only if the hash matches.
- **Clean environment.** The app drops inherited environment variables at launch, and the root shell runs under `env -i` with a fixed `PATH`. This keeps `BASH_ENV`, `SHELLOPTS`/`PS4`, exported bash functions and `PERL5OPT` out of the privileged shell.
- **No shell interpolation.** Each value reaches the shell as its own argument, via AppleScript's `quoted form of`.

## Threat model and limits

- **Protected against:** other local processes, including ones running as you, driving the helper, swapping its code, or injecting code into the app or helper.
- **Not protected against:** malware that already runs as you and replaces the entire app before you launch it, or that shows its own fake prompt. That's true of any app that asks for privileges. For a locked-down install, make the app root-owned:

  ```bash
  sudo chown -R root:wheel "/Applications/DFU Button.app"
  ```

- **Physical access:** anyone who can plug a cable into the target can already put it into DFU by hand. DFU Button doesn't change that.

## Reporting a vulnerability

Please report it privately via **Security → Report a vulnerability** on the [repository page](https://github.com/cmoranhbs/DFU-Button/security), rather than in a public issue.
