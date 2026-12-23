# API reference

The web interface is built on an HTTP API that you can also use from scripts. It is served on port 80. Requests and responses are JSON unless noted.

> **No authentication.** Anyone who can reach the Pi on the network can use the API, including changing settings, rebooting it and controlling a paired LG TV. Keep the Pi on a network you trust.

Protection against requests from other web pages:

- A request that changes something (not GET) and carries a browser `Origin` header for another host is refused. Scripts and `curl` send no `Origin` and are not affected.
- `/api/restart`, `/api/reboot` and `/api/power` only act on POST.
- Installing an update or changing its source (`POST /api/update/apply`, `POST /api/update/repo`) also needs the header `X-PGenerator-Write: 1`.

The endpoints described below are the stable core. Everything else listed under [All routes](#all-routes) exists to drive the web interface and can change between versions.

## Examples

```bash
# Is it up?
curl http://pgenerator.local/api/ping

# Show a 10% window of 75% grey
curl -X POST http://pgenerator.local/api/pattern \
  -H 'Content-Type: application/json' \
  -d '{"name":"patch","r":191,"g":191,"b":191,"size":10}'

# Clear the pattern
curl -X POST http://pgenerator.local/api/pattern -d '{"name":"stop"}'

# Switch to HDR10, 10-bit
curl -X POST http://pgenerator.local/api/config \
  -d '{"signal_mode":"hdr10","max_bpc":"10","eotf":"2","colorimetry":"9"}'
```

## Device and output

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/api/ping` | Health check. Answers even while the Pi is busy. |
| GET | `/api/info` | Device information: hostname, temperature, addresses, Wi-Fi, resolution, connected calibration software. |
| GET | `/api/stats` | CPU, memory and temperature, for the Device Info card. |
| GET | `/api/config` | Current configuration as JSON. |
| POST | `/api/config` | Change settings. The body is a flat object of [configuration keys](Configuration), for example `{"signal_mode":"sdr","max_bpc":"8"}`. If the change needs the renderer restarted, it restarts in the background. |
| GET | `/api/restart/status` | Progress of a renderer restart started by a config change. |
| GET | `/api/modes` | Output modes read from the display's EDID. |
| GET | `/api/capabilities` | What the connected display supports (HDR, Dolby Vision and so on). |
| GET | `/api/infoframes` | The AVI and DRM (HDR) infoframes being sent, as colon-separated hex in wire order. |
| GET | `/api/idle-card` | Idle screen state and the requested-versus-sent signal model. |
| GET | `/api/idle-card/preview.png` | The idle screen as a PNG. |
| POST | `/api/restart` | Restart the pattern renderer. |
| POST | `/api/reboot` | Reboot the Pi. |
| POST | `/api/power` | Shut the Pi down. |

## Patterns

`POST /api/pattern` with a JSON body:

| Field | Meaning |
| --- | --- |
| `name` | `patch`, `window`, `white`, `black`, `red`, `green`, `blue`, `cyan`, `magenta`, `yellow`, `gray50`, `color_bars`, `gray_ramp`, `black_clipping`, `white_clipping`, `apl_clipping`, `overscan`, `stabilization`, `screensaver` or `stop`. |
| `r`, `g`, `b` | Colour for `patch`, as code values from 0 to 255. |
| `input_max` | The scale of `r`, `g`, `b` when you send more precise values: `1023` for 10-bit, `4095` for 12-bit. |
| `size` | Patch size in percent of the screen (default 100). |
| `only_if_idle` | With `stop` or `screensaver`: act only if nothing else is using the display. |

## HDMI-CEC

`GET /api/cec/{command}`, where `{command}` is:

| Command | Action |
| --- | --- |
| `status` | TV power state and CEC addresses. |
| `scan` | List the devices on the HDMI bus. |
| `on`, `wake` | Power the TV on. |
| `off` | Put the TV in standby. |
| `as` | Make the Pi the active source (switch the TV to its input). |
| `volup`, `voldown`, `mute` | Volume control. |

## Network

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/api/wifi/status` | Wi-Fi client status. |
| GET | `/api/wifi/scan` | Scan for Wi-Fi networks. |
| POST | `/api/wifi/connect` | Join a network: `{"ssid":"...","psk":"..."}`. |
| POST | `/api/wifi/disconnect`, `/api/wifi/forget` | Leave or forget the network. |
| GET | `/api/wifi/ap/status` | Access point status. |
| POST | `/api/wifi/ap` | Set the access point name and password. |
| GET | `/api/bluetooth/status` | Bluetooth and PAN status. |
| POST | `/api/bluetooth/pan/restart` | Restart the Bluetooth network. |
| POST | `/api/resolve/connect` | Connect out to a Resolve pattern server. |
| POST | `/api/resolve/disconnect` | Disconnect it. |
| GET | `/api/resolve/status` | Resolve connection status. |

## Meter

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/api/meter/status` | Connected meter and `spotread` availability. |
| GET, POST | `/api/meter/settings` | Load or save meter settings. |
| POST | `/api/meter/read` | Start a single read. |
| GET | `/api/meter/read/result` | Result of the last read. |
| POST | `/api/meter/series` | Start a measurement series. |
| GET | `/api/meter/series/status` | Progress and readings of the running series. |
| POST | `/api/meter/stop` | Stop the running read or series. |
| POST | `/api/meter/reset` | Reset a stuck meter session. |
| GET | `/api/ccss/all` | Bundled and custom meter profiles with their metadata. |
| POST | `/api/ccss/upload` | Upload a CCSS, CCMX, EDR, TI3 or spectral CSV file. |
| POST | `/api/ccss/delete/{filename}` | Delete a custom profile. |

## LG TV

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/api/lg/status` | Pairing and connection state, TV model and CEC detection. |
| GET | `/api/lg/scan` | Look for LG TVs on the network. |
| POST | `/api/lg/connect` | Connect to the selected TV with the saved pairing. |
| POST | `/api/lg/pair-pin/start`, `/api/lg/pair-pin/submit` | First-time pairing with the PIN shown on the TV. |
| POST | `/api/lg/disconnect`, `/api/lg/forget` | Disconnect, or delete the saved pairing. |
| POST | `/api/lg/picture-settings` | Read picture settings, including the active picture mode. |
| POST | `/api/lg/picture-settings/set` | Change picture settings or the picture mode. |
| GET | `/api/lg/calibration-history` | Calibrations uploaded to the TV. |
| POST | `/api/lg/factory-calibration-reset` | Delete the LUTs stored in an SDR picture mode: `{"picture_mode":"filmMaker","signal_mode":"sdr"}`. |

## Updates and backups

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/api/update/check` | Look for a newer release on GitHub. |
| POST | `/api/update/apply` | Download and install it. Needs `X-PGenerator-Write: 1`. |
| GET, POST | `/api/update/repo` | Read or set the repository updates come from: `{"repo":"owner/name"}`. POST needs `X-PGenerator-Write: 1`. |
| POST | `/api/system-backup/export` | Download a settings backup. |
| POST | `/api/system-backup/import` | Restore a settings backup. |
| POST | `/api/submit_logs` | Download a diagnostic log bundle. |
| GET, POST | `/api/boot/fan` | Read the fan setting, CPU temperature and fan state, or set it: `{"setting":"off"}` or a start temperature such as `{"setting":"60"}` (40 to 80 in steps of 5). The reply says whether a reboot is needed. |

## All routes

Every route the web server handles, grouped by area. A method is shown where the server only accepts that one; routes without one answer to the method the web interface uses. Paths in braces take a value.

### `/api/3d-lut`

- `/api/3d-lut/cube`
- POST `/api/3d-lut/delete`
- POST `/api/3d-lut/import`
- POST `/api/3d-lut/import-3dlut`
- `/api/3d-lut/luts`
- POST `/api/3d-lut/solve`
- `/api/3d-lut/solve/status`

### `/api/automation`

- GET `/api/automation/artifact-links`
- POST `/api/automation/control`
- GET `/api/automation/queues`
- POST `/api/automation/queues/delete`
- POST `/api/automation/readiness`
- POST `/api/automation/recipes`
- POST `/api/automation/recipes/delete`
- GET `/api/automation/runs`
- GET `/api/automation/runs/current`
- POST `/api/automation/runs/delete`
- `/api/automation/runs/start`
- `/api/automation/start`

### `/api/awp`

- POST `/api/awp/compute`

### `/api/bluetooth`

- POST `/api/bluetooth/agent`
- POST `/api/bluetooth/discoverable`
- POST `/api/bluetooth/name`
- POST `/api/bluetooth/pan/restart`
- POST `/api/bluetooth/power`
- GET `/api/bluetooth/status`

### `/api/boot`

- `/api/boot/fan`
- `/api/boot/memory`

### `/api/capabilities`

- `/api/capabilities`

### `/api/ccss`

- `/api/ccss/all`
- POST `/api/ccss/create/continue`
- POST `/api/ccss/create/setup/ack`
- POST `/api/ccss/create/start`
- `/api/ccss/create/status`
- POST `/api/ccss/create/stop`
- POST `/api/ccss/delete/{filename}`
- POST `/api/ccss/export`
- `/api/ccss/list`
- POST `/api/ccss/preview`
- POST `/api/ccss/upload`
- POST `/api/ccss/validate`

### `/api/cec`

- GET `/api/cec/{command}`

### `/api/config`

- `/api/config`

### `/api/diagnostic`

- POST `/api/diagnostic/delete`
- POST `/api/diagnostic/download-all`
- `/api/diagnostic/images`
- POST `/api/diagnostic/upload`
- `/api/diagnostic/videos`
- POST `/api/diagnostic/video-sequence`

### `/api/icc`

- `/api/icc/build`
- `/api/icc/companion/ack`
- `/api/icc/companion/build-input`
- `/api/icc/companion/build-result`
- `/api/icc/companion/build-ti3`
- `/api/icc/companion/download`
- `/api/icc/companion/lut-data`
- POST `/api/icc/companion/pair-decide`
- `/api/icc/companion/pair-request`
- `/api/icc/companion/pair-status`
- POST `/api/icc/companion/pattern`
- `/api/icc/companion/poll`
- POST `/api/icc/companion/profile-install`
- `/api/icc/companion/profile-install-data`
- POST `/api/icc/companion/profile-install-result`
- `/api/icc/companion/profile-install-status`
- `/api/icc/companion/settings`
- `/api/icc/companion/status`
- POST `/api/icc/delete`
- `/api/icc/download`
- `/api/icc/finetune`
- `/api/icc/measurements`
- `/api/icc/patches`
- POST `/api/icc/precondition-patches`
- `/api/icc/profiles`
- `/api/icc/reusable`
- `/api/icc/to-cube`
- `/api/icc/validation`

### `/api/idle-card`

- GET `/api/idle-card`
- GET `/api/idle-card/preview.png`

### `/api/info`

- `/api/info`

### `/api/infoframes`

- `/api/infoframes`

### `/api/lg`

- `/api/lg/1d-dpg/read`
- `/api/lg/1d-dpg/upload`
- `/api/lg/3d-lut/probe`
- `/api/lg/3d-lut/reset`
- `/api/lg/3d-lut/upload`
- `/api/lg/autocal/run/begin`
- `/api/lg/autocal/run/end`
- `/api/lg/calibration-history`
- `/api/lg/calibration-history/download`
- `/api/lg/calibration-history/reupload`
- `/api/lg/calibration-mode`
- `/api/lg/connect`
- `/api/lg/detect`
- `/api/lg/disconnect`
- `/api/lg/dv-calman-reset`
- `/api/lg/dv-profile/kill`
- `/api/lg/dv-profile/start`
- `/api/lg/dv-profile/status`
- `/api/lg/dv-profile/stop`
- `/api/lg/dv-profile/upload`
- POST `/api/lg/factory-calibration-reset`
- `/api/lg/forget`
- `/api/lg/hdr-calman-reset`
- `/api/lg/hdr-tone-map/upload`
- `/api/lg/manual-ip`
- `/api/lg/pair-pin/start`
- `/api/lg/pair-pin/submit`
- `/api/lg/panel-protection`
- `/api/lg/picture-settings`
- `/api/lg/picture-settings/apply-all-inputs`
- `/api/lg/picture-settings/reset`
- `/api/lg/picture-settings/set`
- `/api/lg/scan`
- `/api/lg/scan/saved`
- `/api/lg/scan/startup`
- `/api/lg/sdr-calman-reset`
- `/api/lg/status`
- `/api/lg/verify-panel-light`

### `/api/meter`

- POST `/api/meter/clear`
- `/api/meter/custom-series`
- POST `/api/meter/dv-patch-range/detect`
- POST `/api/meter/full-autocal/report-state`
- POST `/api/meter/lg-3d-autocal/kill`
- POST `/api/meter/lg-3d-autocal/retry-upload`
- POST `/api/meter/lg-3d-autocal/start`
- `/api/meter/lg-3d-autocal/status`
- POST `/api/meter/lg-3d-autocal/stop`
- POST `/api/meter/lg-autocal`
- POST `/api/meter/lg-autocal/clear-tonemap-pending`
- POST `/api/meter/lg-autocal/kill`
- `/api/meter/lg-autocal/status`
- POST `/api/meter/lg-autocal/stop`
- POST `/api/meter/read`
- POST `/api/meter/read/ready`
- `/api/meter/read/result`
- POST `/api/meter/reset`
- POST `/api/meter/series`
- POST `/api/meter/series/kill`
- POST `/api/meter/series/ready`
- `/api/meter/series/status`
- POST `/api/meter/series/stop`
- POST `/api/meter/session/stop`
- `/api/meter/settings`
- POST `/api/meter/setup/ack`
- POST `/api/meter/simulate`
- `/api/meter/status`
- POST `/api/meter/stop`
- `/api/meter/stop/status`

### `/api/modes`

- `/api/modes`

### `/api/pattern`

- POST `/api/pattern`

### `/api/ping`

- `/api/ping`

### `/api/power`

- `/api/power`

### `/api/reboot`

- `/api/reboot`

### `/api/resolve`

- POST `/api/resolve/cancel`
- POST `/api/resolve/connect`
- POST `/api/resolve/disconnect`
- `/api/resolve/status`

### `/api/restart`

- `/api/restart`
- GET `/api/restart/status`

### `/api/sessions`

- GET `/api/sessions`
- POST `/api/sessions/current`
- GET `/api/sessions/data`
- POST `/api/sessions/delete`
- POST `/api/sessions/rename`
- POST `/api/sessions/save`

### `/api/stats`

- `/api/stats`

### `/api/submit_logs`

- POST `/api/submit_logs`

### `/api/system-backup`

- POST `/api/system-backup/export`
- POST `/api/system-backup/import`
- POST `/api/system-backup/usb-export`

### `/api/update`

- POST `/api/update/apply`
- `/api/update/check`
- `/api/update/repo`

### `/api/wifi`

- POST `/api/wifi/ap`
- POST `/api/wifi/ap/disable`
- POST `/api/wifi/ap/enable`
- GET `/api/wifi/ap/status`
- POST `/api/wifi/connect`
- POST `/api/wifi/disconnect`
- POST `/api/wifi/forget`
- POST `/api/wifi/radio`
- `/api/wifi/scan`
- `/api/wifi/status`
