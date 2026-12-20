# Smart Life / Tuya Control PG3x Plugin

Local LAN control of compatible Smart Life and Tuya Wi-Fi devices from Universal Devices eisy / PG3x.

Many devices sold for use with the **Smart Life** app are based on the Tuya platform even when the product, packaging, or instructions do not mention Tuya. This plugin supports compatible devices from either the Smart Life or Tuya Smart ecosystem.

The plugin uses TinyTuya for direct local communication with supported devices. Tuya cloud access is needed to obtain the Device ID and Local Key during setup, but normal plugin operation is over the local LAN.

## Features

### Ceiling fans

Supported fan controls:

- Fan On / Off
- Fan speed 1 through 6
- Normal / Sleep / Natural mode
- Forward / Reverse direction
- Light On / Off
- Light brightness 0 through 100%
- Stop timer:
  - Off
  - 1 Hour
  - 2 Hours
  - 4 Hours
  - 8 Hours

### Power-monitoring switches

Supported switch controls and measurements:

- Switch On / Off
- Voltage
- Current
- Power
- Accumulated energy
- Fault status
- Online status

### Dehumidifiers

Supports compatible Smart Life / Tuya dehumidifiers using protocol 3.5 and the documented DPS mapping.

- Power On / Off
- Target humidity: 30–80% in 5% increments
- Fan speed: Low / High
- Indoor humidity and temperature reporting
- Anion generator and child lock controls
- Countdown timer: Cancel / 1 / 2 / 3 hours
- Filter life and fault status reporting
- Celsius / Fahrenheit display selection
- Filter life and runtime reset commands

**Testing status:** DPS mapping and commands have passed simulated tests. Physical dehumidifier communication has not yet been verified.

### RGB / CCT smart lights

Initial support for compatible Tuya Type B color lights using DPS 20–26.

- Power On / Off
- Brightness: 0–100% in white and color modes
- White color temperature: 0–100% (warm to cool)
- Hue: 0–360 degrees
- Saturation: 0–100%
- White, Color, and Scene mode selection
- Music mode status reporting
- Countdown timer: 0–86400 seconds
- Online status and manual device polling
- Automatic light detection through cloud category and DPS analysis

Changing hue or saturation preserves the other color components.
Setting brightness to zero turns the light off while retaining its settings.

**Testing status:** Simulated functional tests have passed using DPS
data supplied by an A19 smart bulb owner. Physical hardware testing
is pending. Other Tuya lighting protocols are not yet supported.

### Simple On/Off outlets

Supported outlet controls:

- Outlet On / Off
- Automatic state refresh every 30 seconds

The plugin supports up to 16 devices of each type: ceiling fans, power-monitoring switches, simple On/Off outlets, dehumidifiers, and color lights.

## Configuration

Configure devices through the plugin's HTML web interface.
The following Custom Parameter names are provided for reference.

### Color lights

Select Light in the web configuration device-type dropdown.
Compatible Type B lights can also be identified automatically
after a successful device connection test.

Configuration parameters:

- `light1_name`
- `light1_id`
- `light1_ip`
- `light1_key`
- `light1_version`

Additional lights use `light2_*` through `light16_*`.
The default protocol version is `3.3`. Use the actual protocol
version reported by the device.

### Ceiling fans

For fan 1:

- `fan1_name`
- `fan1_id`
- `fan1_ip`
- `fan1_key`
- `fan1_version`

For additional fans use `fan2_*`, `fan3_*`, etc., through `fan16_*`.

The tested fan controller uses Tuya protocol version `3.4`.

### Power-monitoring switches

For switch 1:

- `switch1_name`
- `switch1_id`
- `switch1_ip`
- `switch1_key`
- `switch1_version`

For additional switches use `switch2_*`, `switch3_*`, etc., through `switch16_*`.

The tested Smart Life power-monitoring switch uses Tuya protocol version `3.5`.

### Simple On/Off outlets

For outlet 1:

- `outlet1_name`
- `outlet1_id`
- `outlet1_ip`
- `outlet1_key`
- `outlet1_version`

For additional outlets use `outlet2_*`, `outlet3_*`, etc., through `outlet16_*`.

The tested Smart Life On/Off outlet uses Tuya protocol version `3.5`.

### Dehumidifiers

For dehumidifier 1:

- `dehumidifier1_name`
- `dehumidifier1_id`
- `dehumidifier1_ip`
- `dehumidifier1_key`
- `dehumidifier1_version`

For additional dehumidifiers use `dehumidifier2_*` through `dehumidifier16_*`.

The default Tuya protocol version is `3.5`. The `name`, `id`, `ip`, and `key` parameters are required.

### Parameter meanings

`name`
: Display name shown in IoX.

`id`
: Tuya Device ID.

`ip`
: Local IP address of the device.

`key`
: Tuya Local Key.

`version`
: Tuya local protocol version.

Only complete device entries are loaded. Each configured device requires `name`, `id`, `ip`, and `key`.

After changing Custom Parameters, restart the plugin to apply the new configuration.

## Tested Hardware

### Ceiling fan

Tested with a Tuya-based ceiling fan controller:

- Model: FC86B5-5D
- Manufacturer: Shenzhen Funpower General Technology Co., Ltd.
- Tuya protocol: 3.4

Fan DPS mapping:

| DPS | Function |
|---|---|
| 1 | Fan power |
| 2 | Fan mode |
| 3 | Fan speed |
| 8 | Direction |
| 15 | Light power |
| 16 | Light brightness |
| 22 | Stop timer |

Expected fan values:

- Mode: `normal`, `sleep`, `nature`
- Speed: `1` through `6`
- Direction: `forward`, `reverse`
- Timer: `off`, `1hour`, `2hour`, `4hour`, `8hour`

Other ceiling fan controllers may work if they use the same DPS mapping.

### Smart Life power-monitoring switch

Tested with a Smart Life Wi-Fi power-monitoring switch using Tuya protocol 3.5.

Switch DPS mapping:

| DPS | Function |
|---|---|
| 1 | Relay power |
| 17 | Accumulated energy |
| 18 | Current |
| 19 | Power |
| 20 | Voltage |
| 26 | Fault status |
| 66 | Online status |

The tested device reports:

- Energy in thousandths of kWh
- Current in mA
- Power in tenths of a watt
- Voltage in tenths of a volt

The plugin converts these values for display in IoX as kWh, A, W, and V.

Other Smart Life / Tuya power-monitoring switches may work if they use the same DPS mapping.

### Smart Life simple On/Off outlet

Tested with a WP3/5 Smart Life Wi-Fi outlet using Tuya protocol 3.5.

Outlet DPS mapping:

| DPS | Function |
|---|---|
| 1 | Relay power |

The plugin provides local On/Off control and automatically refreshes the
outlet state every 30 seconds.

Other Smart Life / Tuya outlets may work if they use DPS 1 for relay power.

### Smart Life / Tuya dehumidifier (not yet hardware-tested)

The initial implementation targets a Tuya protocol 3.5 dehumidifier with the following DPS mapping, supplied by a device owner.

| DPS | Function |
|---|---|
| 1 | Power |
| 2 | Target humidity |
| 4 | Fan speed (`low`, `high`) |
| 6 | Indoor humidity |
| 7 | Indoor temperature (°C) |
| 10 | Anion generator |
| 16 | Child lock |
| 17 | Countdown (`cancel`, `1h`, `2h`, `3h`) |
| 19 | Fault bitmap |
| 20 | Filter reset |
| 23 | Filter life |
| 24 | Temperature display unit (`c`, `f`) |
| 28 | Runtime reset |

Other dehumidifiers may use different DPS mappings. Compatibility is not guaranteed.

## Requirements

- Universal Devices eisy
- PG3x
- Python 3
- `udi-interface`
- `tinytuya`

Python dependencies are installed from `requirements.txt`.

## Security

The Tuya local key is a credential. Do not publish it, commit it to Git, or include it in support logs.

Configuration is stored in PG3x Custom Parameters rather than in this repository.

## Version

### Version 1.5.1

- Fixed device deletion failure caused by a missing configuration bridge import.
- Configured devices now display their actual saved device type.
- Device type selection is disabled for configured devices.
- Changing a configured device type requires deleting and re-adding the device.
- Automatic type detection remains available for unconfigured devices.

Current version: 1.5.1

Version 1.4.3 automatically repairs backup read permissions on existing HTTPS administrator credential files at web-server startup.

Version 1.4.2 improves reliability of the HTTPS configuration editor by
synchronizing changes directly with the running node server and PG3x custom
parameters. Configuration writes are verified by readback. The editor also
supports node-server restart and IoX node deletion, with improved inventory
handling and authentication-file backup permissions.


## Web Configuration Interface

Smart Life / Tuya Control includes an HTTPS web interface for device
discovery and configuration management.

Open the following address in a browser, replacing the IP address
with the address of your eisy or Polisy:

`https://<eisy-ip>:8767/`

On a new installation, create an administrator password directly
from the web interface. Subsequent visits require administrator login.

The interface supports:

- Managing multiple Tuya cloud accounts.
- Retrieving cloud device information and local keys.
- Scanning the local network for Tuya devices.
- Verifying configured Local Keys against Tuya Cloud.
- Repairing mismatched Local Keys after user confirmation.
- Viewing device inventory and managing selected devices.
- Testing devices and restarting the node server.
- Changing the administrator password.

### Verify and Refresh Device Credentials

Click **Verify Credentials** in the web interface to compare the
Local Keys of all configured devices against your Tuya Cloud accounts.

The results indicate whether each device's credentials match,
are mismatched, cannot be found, cannot be verified, or contain
conflicting or invalid Cloud information.

Verification is read-only and does not change device settings.

If mismatched keys are detected, the interface offers to
**Refresh Credentials**. After confirmation, the plugin retrieves
the current Local Keys directly from Tuya Cloud and updates only
the mismatched keys in PG3x Custom Parameters.

Device IDs, names, IP addresses, protocol versions, and IoX node
addresses remain unchanged. Replacement keys are not displayed
in the verification results.

**Important:** Restart the Smart Life / Tuya node server after
refreshing credentials to apply the corrected keys.

If Cloud retrieval fails or valid matching device information
is unavailable, credentials are not automatically changed.

Sessions expire after one hour of inactivity. Password recovery
requires SSH access to the eisy or Polisy and the device's SSH
username and password. Recovery instructions are provided on the
login page.

The web interface starts and stops automatically with the node server.
HTTPS is used for browser connections.

## Obtaining Your Smart Life / Tuya Device Information

Each device requires five Custom Parameters. Use the `fan1_*` prefix for
a supported ceiling fan, the `switch1_*` prefix for a supported
power-monitoring switch, the `outlet1_*` prefix for a supported simple On/Off outlet,
the `dehumidifier1_*` prefix for a supported dehumidifier,
or the `light1_*` prefix for a compatible color light.

The Device ID and Local Key can be obtained using the TinyTuya setup
wizard. The Tuya cloud is only needed to obtain this information.
Normal operation of the plugin is entirely over the local LAN.

### 1. Pair the Device

The device must first be paired with the Smart Life or Tuya Smart mobile
app.

A product may be advertised only as a **Smart Life** device and may not
mention Tuya. Smart Life devices commonly use the Tuya platform and can
be compatible with this plugin if their local protocol and DPS mapping
are supported.

Make sure the device is working from the mobile app before continuing.

### 2. Create a Tuya Developer Account

Go to:

https://iot.tuya.com/

Create a free Tuya Developer account and log in.

In the Tuya IoT Platform:

1. Select **Cloud**.
2. Select **Create Cloud Project**.
3. Create a Smart Home project.
4. Select the data center/region corresponding to the region used by
   your Smart Life or Tuya Smart account.

After creating the project, open its **Overview** page and locate:

- **Access ID / Client ID**
- **Access Secret / Client Secret**

You will need these two values when running the TinyTuya wizard.

### 3. Link Your Smart Life or Tuya Smart App Account

In your Tuya Cloud project:

1. Open the **Devices** tab.
2. Select **Link Tuya App Account**.
3. Select **Add App Account**.
4. Tuya will display a QR code.
5. Open the Smart Life or Tuya Smart app on your phone.
6. Use the app's QR-code scanner to scan the code.
7. Confirm the account link.

The devices registered in your mobile app should then appear in the
Tuya Cloud project's device list.

### 4. Run the TinyTuya Wizard on eisy

SSH into your eisy and run:

    cd /home/admin
    python3 -m tinytuya wizard

The wizard will ask for information from your Tuya Cloud project,
including:

- API Key - use the **Access ID / Client ID**
- API Secret - use the **Access Secret / Client Secret**
- Region - select the region corresponding to your Tuya project
- Device ID - enter a Device ID from your project, or enter `scan`
  when offered that option

TinyTuya will retrieve the registered devices and their Local Keys.

When complete, it creates a `devices.json` file in the directory from
which the wizard was run.

This file contains the device information and Local Keys needed by the
plugin. Treat it as a credential file and do not commit or publish it.

### 5. Display the Device Information

Run:

    cd /home/admin
    python3 - <<'PY'
    import json

    with open("devices.json") as f:
        devices = json.load(f)

    for d in devices:
        print()
        print("Name:    ", d.get("name"))
        print("ID:      ", d.get("id"))
        print("IP:      ", d.get("ip"))
        print("Key:     ", d.get("key"))
        print("Version: ", d.get("version"))
    PY

Find the device you want to configure.

For a ceiling fan, copy its information into:

    fan1_name
    fan1_id
    fan1_ip
    fan1_key
    fan1_version

For additional fans use:

    fan2_name
    fan2_id
    fan2_ip
    fan2_key
    fan2_version

Continue with `fan3_*`, `fan4_*`, etc. for additional fans.

For a power-monitoring switch use:

    switch1_name
    switch1_id
    switch1_ip
    switch1_key
    switch1_version

For additional switches use `switch2_*`, `switch3_*`, etc.

For a simple On/Off outlet use:

    outlet1_name
    outlet1_id
    outlet1_ip
    outlet1_key
    outlet1_version

For additional outlets use `outlet2_*`, `outlet3_*`, etc.

For a dehumidifier use `dehumidifier1_name`, `dehumidifier1_id`,
`dehumidifier1_ip`, `dehumidifier1_key`, and `dehumidifier1_version`.
Additional dehumidifiers use `dehumidifier2_*` through `dehumidifier16_*`.

For a color light use `light1_name`, `light1_id`, `light1_ip`,
`light1_key`, and `light1_version`.
Additional lights use `light2_*` through `light16_*`.

After entering or changing the Custom Parameters, save the changes and
restart the plugin.

### Important Notes

The `fan*_key`, `switch*_key`, `outlet*_key`, `dehumidifier*_key`, and `light*_key` values are security
credentials. Keep your Tuya Local Keys private and do not post them in
logs, screenshots, support requests, or public repositories.

It is recommended that each device be assigned a DHCP reservation so
its local IP address does not change.

If a Tuya device is reset or removed and re-paired with the mobile app,
its Local Key may change. Run the TinyTuya wizard again to obtain the
new key.

TinyTuya and Tuya are third-party projects/services and their setup
procedures may change over time.


### Cross-Subnet Discovery and IP Address Migration

Version 1.4.8 supports authenticated TCP discovery across routed
networks and IoT VLANs through the HTTPS configuration interface.

- Enter additional private IPv4 subnets in CIDR notation.
- Separate multiple subnets with commas.
- Optionally combine TCP discovery with normal local UDP discovery.
- Allow TCP port 6668 from eisy or Polisy to the IoT network.
- Retrieve valid Local Keys before scanning unconfigured devices.
- Authenticated TCP discovery supports protocols 3.3, 3.4 and 3.5.

When an existing device is discovered at a different IP address,
use Update IP to verify and save its new address while preserving
its existing IoX node and program references.

Restart the node server after updating device IP addresses.
Multiple IP updates can be completed before a single restart.

See PLUGIN_GUIDE.html for detailed instructions.


### Version 1.4.9 — Device Name Synchronization

When a configured device is renamed in Smart Life, retrieve the
cloud devices in the plugin's web configuration interface.
An **Update Name** button appears next to devices whose cloud
name differs from their configured name.

Clicking Update Name updates the saved configuration and immediately
renames the existing IoX node without requiring a plugin restart.

The existing node address, device credentials, and associated IoX
programs are preserved. No additional automatic cloud polling
is required.
