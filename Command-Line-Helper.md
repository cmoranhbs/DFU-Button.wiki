# Command-Line Helper

The app bundles `dfu-helper`, which you can use from Terminal or in scripts:

```bash
H="/Applications/DFU Button.app/Contents/MacOS/dfu-helper"
```

| Command | Root? | What it does |
|---|---|---|
| `"$H" list` | no | Lists every device on a USB-C port: `DEV: <port>\|<name>\|supported\|unsupported\|<reason>\|target\|dfu\|recovery\|debugusb\|<chip>\|<ecid>\|<serial>\|<location>`, then `OK: <count>`. `target` marks the device `dfu` would use by default. `dfu` or `recovery` marks a device in that mode, with its chip ID and ECID; recovery mode adds the serial number. `debugusb` marks Apple's Debug USB device (`05AC:1881`), which newer Macs show in DFU or recovery mode, with its USB location ID; see [How it works](How-It-Works#device-detection-no-root-needed). A DFU device that can't be linked to a port is listed as `DFU: <chip>\|<ecid>[\|<location>]`. |
| `"$H" check-dfu [port]` | no | Which device `dfu` would use (`OK: <port>\|<name>`), or why it would refuse. Sends nothing. |
| `"$H" check-reboot [port]` | no | The same for `reboot` |
| `"$H" detect` | no | Prints `OK: <port>\|<name>` for the device `dfu` would use, e.g. `OK: Port-USB-C@1\|iPad`. If only unsupported devices are connected, it prints `ERR: Studio Display on Port-USB-C@2 is not supported: …`. Exit code 0 if a supported device is found. |
| `"$H" status` | for details | Lists every port controller, with its RID, port name, connection state, firmware mode, and the connected device's name, PD vendor ID and USB-host bit. Without root, the connection details show `(run as root)`. |
| `sudo "$H" dfu [port]` | yes | Restarts a device in DFU mode, e.g. `dfu Port-USB-C@2`, including one in recovery mode. Without a port, it uses the default target. It refuses unsupported devices and devices already in DFU. |
| `sudo "$H" reboot [port]` | yes | Restarts a device normally, e.g. to leave DFU or recovery mode. Without a port, it uses the one device in DFU or recovery mode (or the only Apple device). If more than one device could be meant, it refuses rather than guessing. |

Example `list` output with an iPad, and a Mac in DFU mode:

```
DEV: Port-USB-C@1|iPad|supported||target|||||
DEV: Port-USB-C@2|Apple device|supported|||dfu|8112|1A2B3C4D5E6F||
OK: 2
```

And an iPad in recovery mode:

```
DEV: Port-USB-C@1|Apple device|supported||target|recovery|8027|1A2B3C4D5E6F|DMPXXXXXXXXX|
```

A MacBook Pro with M5 Pro in DFU mode, which shows Apple's Debug USB device instead. The app asks Apple Configurator which mode it's in:

```
DEV: Port-USB-C@2|Macintosh|supported||target|debugusb||||17825792
```

And with a Studio Display:

```
DEV: Port-USB-C@2|Studio Display|unsupported|accessories can't be put into DFU mode||||||
```

Port names are the ones `list` prints, like `Port-USB-C@1`. Quote them if they contain spaces.

## Output format

Every line starts with a prefix:

- `OK: …`: success. The last line of a successful run.
- `ERR: …`: failure. See [Troubleshooting](Troubleshooting) for each message.
- `INFO: …`: details, such as which port was used.

Exit codes: `0` = success, `1` = failure, `2` = unknown command.

## Example: send one specific device to DFU and back

```bash
H="/Applications/DFU Button.app/Contents/MacOS/dfu-helper"
sudo "$H" dfu Port-USB-C@2
```

```bash
sudo "$H" reboot Port-USB-C@2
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
