# Jamf Pro

If your organization uses **Jamf Pro**, DFU Button can show the Jamf record for the device in DFU or recovery mode before you restore it: its name, serial number, model, enrollment and **Activation Lock** status, with a link to the record. The lookup is **read-only**. It never changes anything in Jamf Pro, and it doesn't send any MDM commands.

<p align="center">
  <img src="https://raw.githubusercontent.com/cmoranhbs/DFU-Button/main/docs/jamf-card.png" width="360" alt="DFU panel with the Jamf Pro card">
  <img src="https://raw.githubusercontent.com/cmoranhbs/DFU-Button/main/docs/settings-jamf.png" width="420" alt="Settings, Jamf Pro tab">
</p>

## Setting it up

You need Jamf Pro 10.49 or later, and permission to create API clients.

1. In Jamf Pro, go to **Settings → System → API roles and clients**.
2. On **API Roles**, create a role, such as "DFU Button (read)", with these two privileges only:
   - **Read Mobile Devices**
   - **Read Computers**
3. On **API Clients**, create a client:
   1. Assign it that role.
   2. Turn it on.
   3. Save it.
   4. Click **Generate client secret**, and copy the secret.
4. In DFU Button, choose **DFU Button → Settings…** (⌘,), then the **Jamf Pro** tab.
5. Enter the server, such as `yourcompany.jamfcloud.com`, the **Client ID** and the **Client secret**, then click **Save and Test**. You should see "Signed in to Jamf Pro."

The server address and client ID are saved in DFU Button's preferences. The secret is saved in your **login keychain** (item "DFU Button: Jamf Pro API client"), never in a file. **Remove** deletes all three. DFU Button only connects over HTTPS.

## What it shows

When the selected device is in DFU or recovery mode, a **Jamf Pro** card appears under the panel's buttons:

| Line | From Jamf Pro |
|---|---|
| **Name** | The device's name in Jamf Pro |
| **Serial** | Its serial number |
| **Model** | Its model name and identifier, e.g. `iPad8,11` |
| **Enrollment** | Managed or not, supervised (iPad), and whether it enrolled with **Automated Device Enrollment** |
| **Activation Lock** | **On** or **Off**, as Jamf Pro last saw it |
| **Inventory** | When Jamf Pro last collected its inventory |

**Open Record** opens the device's page in Jamf Pro in your browser. The ↻ button looks it up again.

## Activation Lock bypass codes

Jamf Pro's API doesn't return Activation Lock bypass codes, so DFU Button can't show them. When Activation Lock is **On**, click **Open Record**: the device's record in Jamf Pro shows the bypass code, if Jamf Pro has collected one.

## How it finds the device

| Device | Found by |
|---|---|
| **iPad**, in DFU or recovery mode | Its **UDID**, worked out from the chip ID and ECID that DFU mode reports, in Apple's `0000CPID-00ECID…` format. Jamf Pro records iPads by the same UDID. |
| **Mac or iPad in recovery mode** | Its **serial number**, which recovery mode reports |
| **Mac in DFU mode** | Its **provisioning UDID**. Jamf Pro can't search on that, so DFU Button reads through the computers' hardware details, 1,000 at a time. This can take a few seconds on a large server. |

A device that isn't in DFU or recovery mode can't be looked up yet: a Mac connected by USB-C doesn't report a serial number or UDID until then.

## Requests it makes

All requests go to your Jamf Pro server, and nowhere else:

| Request | Why |
|---|---|
| `POST /api/v1/oauth/token`, or `/api/oauth/token` on older servers | Gets an access token with the client ID and secret |
| `GET /api/v2/mobile-devices/detail?filter=udid=="…"` (or `serialNumber`) | Finds an iPad |
| `GET /api/v4/computers-inventory?filter=hardware.serialNumber=="…"` | Finds a Mac by serial number |
| `GET /api/v4/computers-inventory?section=HARDWARE&page-size=1000&page=…` | Finds a Mac by provisioning UDID |
| `GET /api/v4/computers-inventory-detail/<id>` | Gets that Mac's record |

The access token is kept in memory only, and replaced when it expires.

## If it goes wrong

| What the card says | What to do |
|---|---|
| **Jamf Pro didn't accept the client ID and secret.** | Check the client ID, generate a new secret, and click **Save and Test** again. Check that the API client is turned on. |
| **The Jamf Pro API client needs the Read Mobile Devices and Read Computers privileges.** | Add those privileges to the client's API role. |
| **This server doesn't offer Jamf Pro API clients** | The server is older than Jamf Pro 10.49, or the address is wrong. |
| **Not found in Jamf Pro by its UDID.** | Jamf Pro has no device with that UDID. For a device in recovery mode, DFU Button also searches by serial number. The card then shows what DFU Button knows about the device, so you can search Jamf Pro by hand: its model name and identifier (e.g. MacBook Pro (16-inch PROLED XDR, M5 Pro) · Mac17,12), its serial number when recovery mode reports it (DFU mode doesn't), and its chip, ECID, UDID and port. |
| **Couldn't reach Jamf Pro: …** | Check the server address and the network. |

## Status

Tested in 1.5 against a real Jamf Pro server. It found an iPad in DFU mode and in recovery mode, and a MacBook Pro (Mac14,9) in DFU mode, by its provisioning UDID. **Open Record** uses Jamf Pro's web addresses `mobileDevices.html?id=…` and `computers.html?id=…`, which Jamf doesn't document.
