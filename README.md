# Hubitat Apps & Drivers

Apps and drivers for [Hubitat Elevation](https://hubitat.com/) hubs. Apps generally install from
a single Groovy file and, where applicable, serve a web dashboard directly from the hub; drivers
install from a single Groovy file in the **Drivers Code** editor.

<!-- AUTO:packages -->
## Apps

- [Hub Inspector](HubInspector/) — Diagnostic dashboard for a Hubitat hub: real-time and historical visibility into devices, apps, network, performance, and configuration, served as a web UI from the hub. Also exposes a read-only audit API.
- [Multi-Hub Inventory](MultiHubInventory/) — Read-only cross-hub aggregator that consumes the Hub Inspector audit API from every hub in your fleet for unified device, firmware-drift, and maintenance reports.
- [Hub & Location Event Archive](HubEventArchive/) — Keeps the hub's Hub Events and Location Events past the hub's own limits, in capped File Manager files, with a page to search and zoom through them.
- [Platform Version Switcher](PlatformSwitcher/) — For beta-enrolled hubs: installs the latest public release or the latest beta, switches between stored builds and downloads older version lines, without opening the Diagnostic Tool.
- [Humidity Fan Controller](HumidityFanController/) — Bathroom-fan automation that runs while humidity stays above a reference baseline and stops once it returns, with debounced state transitions and multi-sensor median input.
- [Switch Monitor](SwitchMonitor/) — Watches groups of switches that must stay on (or off): auto-corrects deviations after a grace period, retries to a configurable limit, and notifies on under-watt drops for power-metered loads.
- [Log Monitor](LogMonitor/) — Hub log aggregator: WebSocket bridges to one or more hubs with independent filter configs that route matched lines to notifications, files, or HTTP endpoints.
- [Startup and Shutdown Monitor](StartupShutdownMonitor/) — Drives a virtual contact sensor from hub lifecycle events — opens on manualReboot/manualShutdown/update, closes on systemStart — so rules can gate on restart state.
- [Location Event Mapper](LocationEventMapper/) — Parent/child app that maps selected location events (sunrise/sunset, hub lifecycle, radio state, etc.) onto virtual contact sensor states, so rules can gate on them as triggers or conditions.
- [Mirror Switch](MirrorSwitch/) — Keeps a group of on/off devices in sync: whichever member changes state drives the rest to match, with no ping-pong by construction.
- [Device Swap Helper](DeviceSwapHelper/) — Replaces a device in every app that uses it: lists the apps the hub reports, then swaps through the hub's own Swap Apps Device or, for devices it won't swap, input by input with undo and an audit log.
- [Switched Heater Thermostat](hvac/) — Turns plain switches feeding resistive heaters into a thermostat: a Virtual Thermostat decides, the app drives the switches, with frost protection, power-draw checks and alerts when a heater or sensor fails.
- [HVAC Season Manager](hvac/) — Publishes the heating and cooling season (winter, spring, summer, fall) on a device, from dates fitted to the local climate and the outdoor temperature.
- [Energy From Power](EnergyFromPower/) — Builds an energy total (kWh) from a meter that reports only power and publishes it on an energy meter, so the Power and Energy Tracker can chart it.

## Drivers

- [Aqara Drivers](aqara/) — Zigbee drivers for Aqara / Xiaomi (LUMI) devices: the WSDCGQ11LM temperature/humidity/pressure sensor, the MCCGQ11LM door/window contact sensor, and the WS-USC01 no-neutral wall switch.
- [Xfinity Contact Sensor](XfinityContactSensor/) — Zigbee driver for the Xfinity / Visonic door/window contact sensor with battery reporting.
- [Android TV Remote](androidtv/) — Google TV / Android TV control over the LAN with no bridge: pairing, keys, power, app launch by deep link and the current app. An optional tester app reports how a TV differs from what the driver expects.
- [IKEA Window Blinds](IKEA-Blinds/) — Zigbee driver for IKEA window blind (FYRTUR / KADRILJ family).
- [Sinopé Switch + Dimmer + Thermostats + Water Valve](sinope/) — Zigbee drivers for the Sinopé SW2500ZB switch, DM2500ZB dimmer, TH1123ZB / TH1124ZB line-voltage thermostat, TH1300ZB / TH1320ZB-04 floor thermostat, and VA422xZB water valve (with optional FS422x flow sensor).
- [Stelpro Thermostats](stelpro/) — Zigbee drivers for Stelpro line-voltage thermostats: the Ki (STZB402+), the one built into Orléans convectors (ST218), and the Allia / Hilo HT402.
- [Third Reality Dual Smart Plug](thirdreality/) — Zigbee driver for the Third Reality 3RDP01072Z dual-outlet smart plug with per-outlet power monitoring, plus its outlet component child driver.
- [Third Reality Smart Plug](thirdreality/) — Zigbee on/off plug with power monitoring — the 3RSP02028BZ and behavior-compatible single-outlet Third Reality SKUs.
- [Third Reality Presence Sensor R3](thirdreality/) — Zigbee 3.0 60 GHz mmWave presence sensor with RGB night light, illuminance, and TVOC air-quality sensing — the 3RPL01084Z.
- [Third Reality Water Leak Sensor](thirdreality/) — Zigbee water leak sensor with battery level and siren settings — the 3RWS18BZ.
- [Third Reality Vibration Sensor](thirdreality/) — Zigbee vibration sensor with acceleration, motion, battery level and a cool-down time — the 3RVS01031Z.
- [Matter RVC with Service Area](MatterRVC/) — Matter robot vacuum driver with room cleaning through the Service Area cluster, plus run mode, clean mode, pause, resume and return to dock.

## Integrations

- [FGLair (Fujitsu Mini-Split)](FGLair/) — Controls Fujitsu mini-split heat pumps through the FGLair cloud: mode, setpoints, fan speed, temperatures and defrost status, with optional heating control on room sensors. In beta.

## Browser userscripts

- [Hub Global Search](HubGlobalSearch/) — Userscript that adds one search box (Ctrl+K) to the hub admin UI for devices, rooms, dashboards, apps, rules and code.

## Scripts

- [Hub Socket Stream](HubSocketStream/) — Python script that prints a hub's event, log, Zigbee or Z-Wave stream, logging in when hub security is on.
<!-- /AUTO -->

## Installing

For apps: import the `.groovy` file into the Hubitat **Apps Code** editor — bundled apps that
ship a `*_ui.html` download it into File Manager on first save, so no separate upload is needed.
For drivers: import the `.groovy` file into the **Drivers Code** editor. See each package's README
where present, or the file's header comments, for setup specifics.

## Disclaimer

These apps and drivers are provided **as-is**, with no support offered. Use at your own risk.
