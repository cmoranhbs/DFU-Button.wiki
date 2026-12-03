# Command-Line Helper

The app bundles `dfu-helper`, which you can use from Terminal or in scripts:

```bash
H="/Applications/DFU Button.app/Contents/MacOS/dfu-helper"
```

| Command | Root? | What it does |
|---|---|---|
| `"$H" list` | no | Lists every device on a USB-C port: `DEV: <port>\|<name>\|supported\|unsupported\|<reason>\|target`, then `OK: <count>`. `target` marks the device `dfu` would use. |
| `"$H" detect` | no | Prints `OK: <port>\|<name>` for the device `dfu` would use, e.g. `OK: Port-USB-C@1\|iPad`. If only unsupported devices are connected, it prints `ERR: Studio Display on Port-USB-C@2 is not supported: …`. Exit code 0 if a supported device is found. |
| `"$H" status` | for details | Lists every port controller, with its RID, port name, connection state, firmware mode, and the connected device's name, PD vendor ID and USB-host bit. Without root, the connection details show `(run as root)`. |
| `sudo "$H" dfu` | yes | Restarts the connected target in DFU mode. It refuses unsupported devices. |
| `sudo "$H" reboot` | yes | Restarts the connected target normally, for example to leave DFU mode |

Example `list` output with an iPad and a Studio Display attached:

```
DEV: Port-USB-C@1|iPad|supported||target
DEV: Port-USB-C@2|Studio Display|unsupported|accessories can't be put into DFU mode|
OK: 2
```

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
