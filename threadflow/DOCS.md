# ThreadFlow

ThreadFlow shows your Thread network as a live 3D graph and tells you in plain language what is
wrong with it. It also manages your Matter devices: identify, rename, share with other apps,
remove fabrics and add new devices.

## Requirements

- The **Matter Server** app with a Thread network. ThreadFlow needs the matter.js based Matter
  server for the Thread diagnostics. With the older python-matter-server it only sees the Matter
  devices, not the routers between them.
- Optional: the **OpenThread Border Router** app or another OpenThread border router with its
  REST API on port 8081. It adds the border router itself, the network data and the spectrum.

## Getting started

1. Install the app and start it.
2. Turn on **Show in sidebar** on the app page, then open **ThreadFlow** in the sidebar. Or
   click **Open web UI**.

ThreadFlow finds the Matter Server app and the border router by itself. If it does not, enter
their addresses in the configuration.

Device names and rooms come from Home Assistant automatically. You do not need a token.

## Configuration

| Option | Meaning |
| --- | --- |
| `matter_server_url` | WebSocket address of the Matter server, e.g. `ws://192.168.1.10:5580/ws`. Leave empty to find it automatically. |
| `otbr_url` | REST API of the OpenThread border router, e.g. `http://192.168.1.10:8081`. Leave empty to find it automatically. |
| `read_only` | Turns off all device actions. ThreadFlow then only shows the network. |
| `language` | Language of notifications and of the Home Assistant entities created over MQTT. |
| `diag_refresh_seconds` | How often to query the Thread diagnostics over the radio. Default 300 seconds. |
| `auto_revive` | Re-interviews devices whose Matter connection hangs while their radio is still alive, at most once an hour each. |
| `firmware_check` | Looks up firmware updates in the Matter DCL. Only vendor and product ID are sent. |
| `firmware_beta` | Also shows beta firmware from the DCL test net. |
| `notify_level` | Which findings are sent as notifications: `warning` or only `critical`. |
| `ntfy_url`, `ntfy_token` | Notifications to an ntfy topic, e.g. `https://ntfy.sh/my-thread`. |
| `pushover_token`, `pushover_user` | Notifications through Pushover. |
| `webhook_url` | POSTs `{source, title, message, severity}` as JSON. |
| `mqtt_url`, `mqtt_user`, `mqtt_password` | Adds ThreadFlow to Home Assistant through MQTT discovery: health score, error rate, routers, devices, warnings and a problem sensor for automations. Example: `mqtt://core-mosquitto:1883`. |

## Access

ThreadFlow opens through Home Assistant only, so only Home Assistant users can reach it. Device
actions work for every user who can open the panel. Turn on `read_only` if that is too much.

Scanning QR codes needs Home Assistant over HTTPS, because browsers only allow the camera there.

## Data

The history of the mesh is kept in the app's own storage and is part of Home Assistant backups.

## Support

Report problems at <https://github.com/Schnuecks/threadflow/issues>.
