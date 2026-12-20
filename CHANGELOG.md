# Changelog

## 1.5.1

- Fixed device deletion failure caused by an undefined request_bridge reference.
- Corrected configured device type display and icons.
- Disabled device type selection for configured devices.
- Preserved automatic detection for unconfigured devices.
- Verified device deletion, persistent configuration removal, and reinstallation on eisy.

## 1.5.0

- Added initial Tuya Type B RGB/CCT smart light support.
- Added up to 16 independently configured color lights.
- Added power, brightness, white temperature, hue, saturation,
  operating mode, countdown timer, and online status controls or reporting.
- Preserve HSV components when adjusting individual color settings.
- Added ordered light commands and independent device polling.
- Added Light selection and automatic detection in the HTML interface.
- Added Type B DPS validation for light device replacements.
- Improved device-type preview and dropdown icon updates.
- Passed simulated functional and profile consistency tests.
- Physical smart light testing is pending.

## 1.4.9

- Added Update Name button to synchronize renamed Smart Life devices with IoX.
- Device names are updated immediately without requiring a plugin restart.
- Existing node addresses and associated IoX programs are preserved.
- Improved manual Poll Device command ordering for switches and outlets.

## 1.4.8

- Added optional cross-subnet and VLAN discovery using authenticated TCP connections on port 6668.
- Support multiple private IPv4 subnets using comma-separated CIDR notation.
- Retain optional local UDP discovery and remember network scan settings.
- Improve scan performance through parallel probing and prioritization of known device IP addresses.
- Improve discovery reliability with longer connection timeouts and retries for configured IP addresses.
- Add Update IP functionality for configured devices discovered at a new IP address.
- Verify communication at the new IP before updating configuration while preserving the existing IoX node.
- Display persistent, larger network discovery results.
- Add Restart Now and Restart Later options after IP updates.
- Highlight the restart button until a successful restart.
- Fix a missing configuration bridge import in the HTML restart function.

## 1.4.7

- Added Download JSON button after a successful device connection test in the HTML configuration interface.
- Export device name, selected type, device ID, protocol version, and raw Tuya DPS values.
- Allow users to collect diagnostic data for unsupported Tuya devices without SSH access or adding them to IoX.
- Exclude local keys and cloud credentials from downloaded JSON files.
- Preserve existing connection testing and device replacement functionality.

## 1.4.6

- Automatically redirect HTTP to HTTPS on web editor port 8767.
- Allow pressing Enter in the password field to log in.
- Preserve existing HTTPS authentication and CSRF protection.

## 1.4.5

- Automatically detect Tuya smart plugs with energy monitoring and classify them as Power Monitors.
- Correct Power Monitor Online status using successful local communication instead of DPS 66.
- Fix HTML configuration editor readback through the eisy-ui configuration bridge.
- Preserve manual device-type selections and existing configurations.


## 1.4.4
- Added a Poll Device command to individual fans, switches, outlets, and dehumidifiers.
- Poll Device requests fresh status from only the selected device.
- Preserved existing Query commands and automatic polling behavior.

## 1.4.3

- Automatically repair eisy-ui backup read permissions on existing HTTPS administrator credential files when the web server starts.
- Preserve existing credentials without requiring a password reset.

## 1.4.2

- Added a private configuration bridge between the HTTPS web editor and the node server.
- Synchronized HTML editor changes with PG3x custom parameters, including readback verification.
- Added node-server restart and IoX node deletion through the configuration bridge.
- Improved configuration inventory handling and web-session status messages.
- Preserved eisy-ui backup access to administrator authentication files after credential updates.

## 1.4.1

- Added verification of configured Local Keys against Tuya Cloud.
- Added confirmed repair of mismatched Local Keys without changing
  device IDs, IP addresses, names, or IoX node addresses.
- Added safeguards against missing, invalid, or conflicting Cloud keys.
- Improved LAN discovery reliability using TinyTuya's default scan settings.
- Enlarged progress indicators and improved verification results.
- Updated web configuration and Store documentation.

## 1.4.0

- Added an HTTPS web configuration interface on port 8767.
- Added first-time administrator password creation through the browser.
- Added administrator login, logout, password changes, and SSH-assisted recovery.
- Added secure password hashing, session cookies, and one-hour idle expiration.
- Added request-origin validation and protection for configuration-changing requests.
- Added automatic web-interface startup and shutdown with the PG3x node server.
- Added automatic HTTPS certificate selection based on the installed PG3x slot.
- Added cloud account management, device discovery, local-network scanning,
  device inventory, configuration management, device testing, and node-server restart.
- Added FastAPI and Uvicorn to installation requirements.

## 1.3.3

- Fixed fan status reporting compatibility with IoX 6.1.2.
- Explicitly republish fan node drivers after querying device status.
- No changes to polling intervals, socket handling, or device commands.

## 1.3.2

- Fixed offline devices blocking other Tuya devices using independent background workers.
- Added nonblocking commands, polling, and startup queries.
- Preserved ordered commands for fans and dehumidifiers.
- Reduced socket timeouts and retries.
- Tested fans and outlets, including both fans offline; other device types await testing.


## 1.3.1

- Added eight individual dehumidifier fault indicators:
  Tank Full, Clean Filter, E1 Error, Low Temperature,
  High Temperature, Low Humidity, Coil Fault, and Motor Fault.
- Decode each fault independently from DPS 19, supporting
  multiple simultaneous faults.
- Retained the original Fault Bitmap for diagnostics.
- No changes to device control commands.
- Individual fault indicators await hardware validation.

## 1.3.0
- Added Smart Life / Tuya dehumidifier support using `dehumidifier1_*` through `dehumidifier16_*` Custom Parameters.
- Added power control, target humidity adjustment, and low/high fan speed control.
- Added reporting of indoor humidity, temperature, filter life, and fault status.
- Added controls for the anion generator, child lock, countdown timer, and temperature display units.
- Added filter-life and runtime reset commands.
- Added independent dehumidifier polling and IoX node profiles.
- Tested DPS mapping and commands with simulated device responses; physical dehumidifier testing is pending.


## 1.2.1
- Added support for simple Smart Life / Tuya On/Off outlets using the `outlet1_*` through `outlet16_*` Custom Parameters.
- Added independent 30-second state polling for simple outlets.
- Added independent 30-second metering and state polling for power-monitoring switches.
- Power switches and outlets now confirm the actual relay state after On/Off commands.
- Disabled persistent TinyTuya sockets for protocol 3.5 switches and outlets to avoid stale idle connections; persistent sockets remain enabled for ceiling fans.

## 1.2.0
- Renamed the user-facing plugin to Smart Life / Tuya Control to make compatibility clearer for devices sold for use with the Smart Life app.
- Added support for Smart Life / Tuya power-monitoring switches using the `switch1_*` through `switch16_*` Custom Parameters.
- Added local relay On/Off control.
- Added voltage, current, power, accumulated energy, fault, and online status reporting.
- Added support for the tested Tuya protocol 3.5 power-monitoring switch while retaining existing protocol 3.4 ceiling fan support.
- Added persistent TinyTuya sockets to reduce repeated connection setup and investigate intermittent local-interface lockups.
- Added protection against accidentally committing TinyTuya credential and discovery files.

## 1.1.4
- Fan Speed commands now send fan power ON and the requested speed in a single Tuya command, improving reliable speed changes when the fan is off.

## 1.1.3
- Fan Speed commands now automatically turn the fan on before setting the requested speed.
- Improves IoX scene support by allowing a scene to turn on a fan and set its speed with a single responder command.

## 1.1.2
- Added detailed Tuya device setup instructions, including obtaining Device IDs and Local Keys using TinyTuya.
- Changed fan nodes to use the generic controller icon.

## 1.1.1
- Added a setup notice when the plugin has not yet been configured.
- Added MIT license.

## 1.1.0
- Support for up to 16 Tuya ceiling fans
- Configuration through PG3x Custom Parameters
- Local LAN control without Tuya cloud access during normal operation
- Fan power and 6-speed control
- Normal, Sleep, and Natural operating modes
- Forward and reverse direction
- Light power and brightness control
- Stop timer control
- Improved configuration validation and connection status
