---
title: MQTT
sidebar:
  order: 99
---


If you end up deploying a fleet of ESP32s in your home, it can quickly become painful to go to each device to update settings.

Any standard MQTT client works for inspecting and updating settings — [MQTT Explorer](https://mqtt-explorer.com) for a GUI, or the `mosquitto_sub` / `mosquitto_pub` CLI tools (they ship with the Mosquitto project but talk to any MQTT broker).


```bash
mosquitto_sub -h homeassistant.local -u <username> -P <password> -v -t "espresense/rooms/kitchen/#"
```

:::note
For configuration of the Companion App also check the [Companion MQTT](/companion/installation/#mqtt-setup) section.
:::

## Topic shape

The firmware uses one base topic prefix, `espresense`, hard-coded as the `CHANNEL`. Everything below that is built up from your room slug:

```
espresense/rooms/<room>/<key>           # node-side state / settings (retained)
espresense/rooms/<room>/<key>/set       # write a setting (publish to this)
espresense/rooms/<room>/telemetry       # JSON metrics (non-retained)
espresense/rooms/<room>/status          # online / offline (LWT, retained)
espresense/devices/<id>/<room>          # per-device distance (when pub_devices=on)
espresense/settings/<id>/config         # global device-config (Companion writes here)
```

`<room>` is the room name, slugified (uppercase/spaces are normalised to a slug).

A `<room>` of `*` matches every node and is the recommended way to roll a setting out to a fleet. Publish with the **retain** flag set on `*` topics and newly-joining nodes will also pick up that setting at startup.

## Reading current settings

When a node connects, it publishes a retained snapshot of its current settings under `espresense/rooms/<room>/...`. Subscribe to the room to see them:

```text
espresense/rooms/study/status        online
espresense/rooms/study/name          Study
espresense/rooms/study/max_distance  16.0
espresense/rooms/study/absorption    2.7
espresense/rooms/study/tx_ref_rssi   -59
espresense/rooms/study/rx_offset_rssi 0
espresense/rooms/study/query
espresense/rooms/study/include       apple:aaaayyyy iBeacon:232323
espresense/rooms/study/exclude       sonos:xxxx sonos:yyyy
espresense/rooms/study/known_macs    aabbccddeeff 112233445566
espresense/rooms/study/known_irks
espresense/rooms/study/count_ids
espresense/rooms/study/auto_update   OFF
espresense/rooms/study/prerelease    OFF
espresense/rooms/study/arduino_ota   OFF
```

Sensor and GPIO state (when configured) also appears under the same room prefix — see [Published topics](#published-topics) below.

## Updating settings

Publish to `<key>/set` to change a setting on one node:

```bash
mosquitto_pub -h homeassistant.local -u <username> -P <password> \
  -t "espresense/rooms/kitchen/auto_update/set" -m "ON" -d
```

Use a room of `*` to update every ESPresense node at once. Add `-r` (retain) and new nodes joining later will apply the same value on first boot:

```bash
mosquitto_pub -h homeassistant.local -u <username> -P <password> \
  -t "espresense/rooms/*/absorption/set" -m "3.0" -r
```

## Settings reference

### Core BLE

| Setting | Type | Default | Description |
|---|---|---|---|
| `max_distance` | float (0–100) | `16` | Maximum distance (m) to report. Devices computed beyond this are dropped; `0` = no limit. Stored (and named in the web UI / templates) as `max_dist`. |
| `absorption` | float (1–5) | `2.7` | Environmental absorption / path-loss factor. Higher = signal attenuates faster. |
| `skip_distance` | float (0–10) | `0.5` | Report immediately if the beacon has moved more than this (m). Stored as `skip_dist`. |
| `skip_ms` | integer (0–3000000) | `5000` | Skip reporting if the message is younger than this (ms). Reduces MQTT chatter. |
| `max_divisor` | integer (2–10) | `10` | Maximum divisor for the report interval. Larger movements divide `skip_ms` to report sooner. |
| `forget_ms` | integer (0–3000000) | `150000` | Forget (drop) a fingerprint if not seen for this long (ms). |
| `rssi_window_ms` | integer (100–60000) | `15000` | RSSI smoothing window (ms). Lower responds faster but is noisier. |
| `max_fingerprints` | integer (16–2048) | `45` (`150` on ESP32-S3, `100` on ESP32-C3, `200` on ESP32-C6) | Maximum number of tracked BLE fingerprints. **Boot only** — no `/set` handler; set it on the Settings page. |

### Calibration (RSSI)

| Setting | Type | Default | Description |
|---|---|---|---|
| `ref_rssi` | integer (-100 to 100) | `-65` | RSSI expected from a 0 dBm transmitter at 1 m. **Not** used for iBeacon / Eddystone (those carry their own calibrated RSSI). |
| `tx_ref_rssi` | integer (-100 to 0) | `-59` | RSSI expected from this node's iBeacon transmit power at 1 m. |
| `rx_offset_rssi` | integer (-100 to 100) | `0` | Per-node receiver offset in dB, **added** to every reading: `+5` if this node reads 5 dB weak, `-5` if strong. Replaces v4's `rx_adj_rssi` (which was subtracted); `rx_adj_rssi/set` is still accepted as a deprecated alias and stored negated. |

See [Calibration](/guides/calibration) for the full procedure.

### Scanning / filtering

| Setting | Type | Default | Description |
|---|---|---|---|
| `include` | string | `""` | Whitespace-separated allow-list of device id prefixes. If set, ONLY matching ids are published. Example: `apple:iphone10-6 apple:iphone13-2`. |
| `exclude` | string | `""` | Whitespace-separated deny-list of device id prefixes. Filtered out before publish. Example: `exp:20 apple:iphone10-6`. |
| `known_macs` | string | `""` | Whitespace-separated BLE MACs (no colons, lowercase) treated as stable ids. Useful for devices that advertise a random-but-static MAC. Published as `known:<mac>`. |
| `known_irks` | string | `""` | Whitespace-separated 32-hex-character IRKs for resolving Apple random-resolvable MACs into a stable id. See [Apple devices](/apple) for how to extract them. |
| `query` | string | `""` | Whitespace-separated id prefixes to **actively connect** to over BLE and ask for Room Assistant / model / name characteristics. Example: `flora:` for Mi Flora plant sensors. |
| `requery_ms` | integer | `300` s | How often to re-issue active queries against matched devices. Stored and shown in the web UI in seconds (30–3600), but the `requery_ms/set` payload is in **milliseconds** (e.g. `300000`). |

### Counting

The count feature publishes a sensor with the number of unique devices currently within the count window. Useful when you can't fingerprint individuals but the population count itself is informative (e.g. `exp:20` COVID exposure apps, generic `apple:`).

| Setting | Type | Default | Description |
|---|---|---|---|
| `count_ids` | string | `""` | Whitespace-separated id prefixes to count. |
| `count_enter` | float (0–100) | `2.0` | Start counting a device once it's closer than this (m). |
| `count_exit` | float (0–100) | `4.0` | Stop counting once it's farther than this (m). Higher than `count_enter` creates hysteresis to prevent flapping. |
| `count_ms` | integer ms (0–3000000) | `10000` | Stop counting a device if its last advertisement is older than this. |

### Network / MQTT

These are configured at boot (over the captive portal / Network page) and **cannot** be changed live over MQTT except where noted — the node must be restarted for them to take effect.

| Setting | Type | Default | Description |
|---|---|---|---|
| `wifi-ssid` | string | (empty) | Wi-Fi SSID. Can also be re-written via MQTT (`<room>/wifi-ssid/set`). |
| `wifi-password` | string | (empty) | Wi-Fi password. Same MQTT setter as above. |
| `ap-password` | string | (empty) | Password for the fallback configuration AP. 8–63 characters for WPA2; empty or shorter leaves the AP open. **UI only** — not settable over MQTT. |
| `wifi_timeout` | integer seconds | `60` | Seconds to wait for Wi-Fi before falling back to the captive portal. `-1` = wait forever. |
| `portal_timeout` | integer seconds | `300` | Seconds after boot before a node still in the captive portal reboots and retries Wi-Fi. |
| `mqtt_host` | string | (build default) | MQTT broker: a hostname or IP (port 1883), `host:port`, or a URL — `mqtt://host[:port]`, or `mqtts://host[:port]` for TLS (port 8883 by default). Replaces v4's separate `mqtt_port`, which is folded in on upgrade. Can be changed over MQTT with `<room>/mqtt-url/set` (see [Commands](#commands)). |
| `mqtt_user` / `mqtt_pass` | string | (empty) | Broker credentials. Set in the UI, or over MQTT as part of the `mqtt-url/set` URL (`mqtts://user:pass@host`). |
| `mqtt_ca` | PEM text | (empty) | CA certificate for an `mqtts://` broker. Empty = the built-in public CA bundle. |
| `discovery` | checkbox | `ON` | Publish Home Assistant MQTT-discovery payloads on connect. |
| `discovery_prefix` | string | `homeassistant` | Home Assistant discovery prefix. Only change if your HA install uses a non-default prefix. |
| `pub_tele` | checkbox | `ON` | Publish to `<room>/telemetry` (uptime, free heap, scan counters, etc.). |
| `pub_devices` | checkbox | `ON` | Publish per-device distances to `espresense/devices/<id>/<room>` (the flat per-device topic shape). |

### Updates / OTA

| Setting | Type | Default | Description |
|---|---|---|---|
| `auto_update` | ON / OFF | `OFF` | Check GitHub for new firmware on a 15-minute interval and auto-flash if available. |
| `prerelease` | ON / OFF | `OFF` | Include pre-release builds when auto-checking. |
| `arduino_ota` | ON / OFF | `OFF` | Enable the Arduino OTA / espota protocol (`tools/espota.py`). Keep off for less RAM use and a smaller attack surface. There is no OTA password. |
| `update` | string URL | `""` | If set, the node fetches firmware from this URL on next boot. A non-empty value that doesn't start with `http` means “use the built-in release URL”. Cleared after success **and** after failure; the reason for a failure is published to `update_error`. |

### Commands

| Topic | Payload | Action |
|---|---|---|
| `<room>/restart/set` *(or `reboot/set`)* | (any) | Restart the node immediately. |
| `<room>/update/set` | `http(s)://...` or any non-URL value | With a URL: fetch firmware from that URL and reboot. With any non-empty value that doesn't start with `http` (e.g. `PRESS`): reboot and update from the built-in release URL. |
| `<room>/name/set` | string | Rename the room (saved; takes effect after a restart). Slugified to form the device id. Empty payload resets to the MAC. |
| `<room>/mqtt-url/set` | `mqtt://…` or `mqtts://…` URL | Save a new broker URL and restart. To change the credentials too, put them in the URL (`mqtts://user:pass@broker`; %-encode any `/ ? #` in the password); without them the saved credentials are kept. The node redacts credentials from its log, but anyone who can read the topic on your broker sees the URL, so clear a retained message once the fleet has moved. The CA certificate can't be changed this way, so a broker that needs a different private CA must be set in the UI. Works on the `*` room, so one retained publish moves the fleet; the URL already in use is ignored, so a retained message doesn't cause a restart loop. Non-URL values and other schemes are refused. |
| `<room>/enroll/set` | `id\|name` or `name` or `PRESS` | Enter BLE enrollment mode for 2 minutes. See [Apple devices → Enrollment](/apple/#enrollment-easiest). |
| `<room>/cancelEnroll/set` | (any) | Leave enrollment mode immediately. |

## Published topics

All topics under `espresense/rooms/<room>/...` are retained unless noted.

### Status

| Topic | Payload | Notes |
|---|---|---|
| `status` | `online` / `offline` | LWT — `offline` is published automatically on disconnect. |
| `name` | string | Current room display name. |
| `telemetry` | JSON | Non-retained. Includes `uptime`, `freeHeap`, scan counters, and `count` when `count_ids` is set. |

### Settings snapshot (on connect)

Republished retained when the node comes back online so a fresh subscriber sees the current values:

`max_distance`, `absorption`, `tx_ref_rssi`, `rx_offset_rssi`, `query`, `include`, `exclude`, `known_macs`, `known_irks`, `count_ids`, plus updater state (`auto_update`, `prerelease`, `arduino_ota`) and the last update failure (`update_error`). An empty retained `rx_adj_rssi` is also published, to clear the value older firmware left behind.

### Inputs and outputs

Published for each input and output set up on the [Hardware](/configuration/hardware) page. `<n>` is its place in the list, starting at 1:

| Topic | Payload | Notes |
|---|---|---|
| `input_<n>` | `ON` / `OFF` | An input (motion sensor, button or switch). |
| `output_<n>` | `ON` / `OFF` | An output (relay). Not published for Always High / Always Low outputs. |
| `output_<n>/set` | `ON` / `OFF` / `TOGGLE` | Switch an output. |

v4's `pir`, `radar`, `motion`, `switch`, `switch_1`/`switch_2`, `button` and `button_1`/`button_2` topics are gone in v5; see [Upgrading from v4 to v5](/upgrading-to-v5#home-assistant-entities).

### Energy meter

Published every 10 seconds when an [energy meter](/configuration/hardware#energy-meter) is set up: `power` (W), `energy` (kWh), and, when the chip measures them, `voltage` (V) and `current` (A).

### LEDs

For each LED with **LED Control = MQTT** ([Hardware → MQTT LED control](/configuration/hardware#mqtt-led-control)). `<n>` is its place in the LED list, 1 to 4:

| Topic | Payload | Notes |
|---|---|---|
| `led_<n>` | JSON state | Published when the LED changes. |
| `led_<n>/set` | JSON command | See the LED control example below. |

### Per-device topics

When `pub_devices` is on (default), each tracked device is published to a flat topic under `espresense/devices/`:

```
espresense/devices/<device-id>/<room>          # JSON: id, distance, rssi, name, …
espresense/devices/<device-id>/<room>/<report> # individual sub-reports (rare)
```

Payloads are non-retained. The top-level topic carries a single JSON object — the same shape `GET /json/devices` returns for one device. `<device-id>` is whatever the node settled on (`apple:iphone15-3`, `irk:…`, `known:…`, `iBeacon:…`, etc.). This is the topic shape Home Assistant's `mqtt_room` integration consumes.

### Subscribed topics

The firmware subscribes to three topics on connect:

| Topic | Used for |
|---|---|
| `espresense/rooms/*/+/set` | Fleet-wide setting writes (the `*` wildcard). |
| `espresense/rooms/<this-room>/+/set` | Per-node setting writes. |
| `espresense/settings/+/config` | Device-level enrollment configs published by the Companion (or by `POST /json/configs`). The `+` is the device id; the payload is the same JSON used by [REST `/json/configs`](/configuration/rest-api/#post-jsonconfigs). |

## Examples

### Filter to only track Apple devices

```bash
mosquitto_pub -h homeassistant.local -u <username> -P <password> \
  -t "espresense/rooms/kitchen/include/set" -m "apple:"
```

### Set maximum distance to 10 meters

```bash
mosquitto_pub -h homeassistant.local -u <username> -P <password> \
  -t "espresense/rooms/kitchen/max_distance/set" -m "10.0"
```

### Enable auto-update on every node (and new joiners)

```bash
mosquitto_pub -h homeassistant.local -u <username> -P <password> \
  -t "espresense/rooms/*/auto_update/set" -m "ON" -r
```

### Adjust RSSI for a node with a weak antenna

```bash
mosquitto_pub -h homeassistant.local -u <username> -P <password> \
  -t "espresense/rooms/kitchen/rx_offset_rssi/set" -m "10"
```

### Start enrollment for a new device

```bash
mosquitto_pub -h homeassistant.local -u <username> -P <password> \
  -t "espresense/rooms/kitchen/enroll/set" -m "myphone:abcdef|My Phone"
```

### Update absorption everywhere

```bash
mosquitto_pub -h homeassistant.local -u <username> -P <password> \
  -t "espresense/rooms/*/absorption/set" -m "3.0" -r
```

### Control an MQTT-mode LED

```bash
mosquitto_pub -h homeassistant.local -u <username> -P <password> \
  -t "espresense/rooms/kitchen/led_1/set" \
  -m '{"state":"ON","brightness":64,"color":{"r":255,"g":128,"b":0}}'
```

Accepted JSON keys: `state` (`ON`/`OFF`), `brightness` (0–255), `color.r`/`g`/`b`, `white_value` (0–255), `color_temp`, and `effect`. Supported keys depend on the LED's color mode.

---

*Last verified against firmware source (`main` @ 9f982a7, 2026-12-09).*
