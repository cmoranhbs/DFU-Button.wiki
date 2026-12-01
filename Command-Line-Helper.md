# Command-Line Helper

The app bundles `dfu-helper`, which you can use from Terminal or in scripts:

```bash
H="/Applications/DFU Button.app/Contents/MacOS/dfu-helper"
```

| Command | Root? | What it does |
|---|---|---|
| `"$H" detect` | no | Prints `OK: <port>\|<product>` for the Apple device in use, e.g. `OK: Port-USB-C@1\|iPad`. The product part may be empty. Exit code 0 if a device is found. |
| `"$H" status` | for details | Lists every port controller, with its RID, port name, connection state and firmware mode. Without root, the connection details show `(run as root)`. |
| `sudo "$H" dfu` | yes | Restarts the connected target in DFU mode |
| `sudo "$H" reboot` | yes | Restarts the connected target normally, for example to leave DFU mode |

## Output format

Every line starts with a prefix:

- `OK: …`: success. The last line of a successful run.
- `ERR: …`: failure. See [Troubleshooting](Troubleshooting) for each message.
- `INFO: …`: details, such as which port was used.

Exit codes: `0` = success, `1` = failure, `2` = unknown command.

## Example: wait for a device, then send it to DFU

```bash
H="/Applications/DFU Button.app/Contents/MacOS/dfu-helper"
until "$H" detect >/dev/null; do sleep 1; done
sudo "$H" dfu
```

```bash
until ioreg -p IOUSB -w0 | grep -q "DFU Mode"; do sleep 1; done; echo "In DFU"
```

## Using Apple Configurator's `cfgutil` afterwards

Once the device is in DFU mode, Apple Configurator's command-line tool can see it and restore it. Install it from **Apple Configurator → Install Automation Tools…**:

```bash
cfgutil list
```

```bash
cfgutil restore
```
