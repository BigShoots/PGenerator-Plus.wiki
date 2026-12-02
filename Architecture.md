# Architecture

This page is for developers and for anyone integrating with PGenerator+. For using it, start at [Home](Home).

## Overview

```
Boot: /etc/init.d/rcPGenerator: splash image, hostname, network setup
      (Ethernet, Wi-Fi access point, Bluetooth PAN, direct Ethernet)
  ↓
systemd PGenerator.service → /etc/init.d/PGenerator start
  ↓
PGeneratord.pl (Perl daemon, runs as the unprivileged user "pgenerator")
  ├─ TCP 85     pattern protocol (ColourSpace, LightSpace, HCFR, PGenerator 1.6 clients)
  ├─ TCP 2100   Calman UPGCI
  ├─ TCP 2101   RPC service
  ├─ TCP 80     web interface and JSON API
  ├─ UDP 5353   mDNS responder (pgenerator.local)
  ├─ UDP 1977   discovery ("Who is a PGenerator" → "I am a PGenerator <name>")
  ├─ UDP 3529   RPC discovery
  ├─ TCP 20002  Resolve client (outbound, to the calibration PC)
  └─ starts PGeneratord, the C++ renderer (PGeneratord.dv for Dolby Vision)
```

Since version 2.16.1 one Raspberry Pi OS Bookworm (armhf) image runs on both the Pi 4 and the Pi 5. Older Pi 4 releases used a BiasiLinux image with kernel 5.10.

## Renderer

`PGeneratord` is an openFrameworks application that draws patterns with OpenGL ES through DRM/KMS and sets the HDMI signalling itself. The daemon picks `PGeneratord` or `PGeneratord.dv` according to `dv_status` in the configuration.

### Pattern IPC

The daemon writes each pattern to `/var/lib/PGenerator/operations.txt`; the renderer reads it and draws it:

```
PATTERN_NAME=TestPattern
BITS=8
DRAW=RECTANGLE
DIM=1920,1080
RGB=255,128,0
BG=0,0,0
POSITION=0,0
END=1
FRAME=1
```

### HDMI signalling

- **AVI infoframe:** colour format, colorimetry and quantisation range, from the connector properties `output format`, `Colorspace` and `Broadcast RGB`. On Bookworm, `Broadcast RGB` numbers differ from the configuration file (conf `1` = Limited, `2` = Full; Broadcast RGB `1` = Full, `2` = Limited), and the daemon maps between them.
- **HDR (DRM) infoframe:** the `HDR_OUTPUT_METADATA` connector property. The renderer rebuilds it from the configuration file on every atomic commit, so it is the source of truth on the wire. In SDR the renderer sends an explicit EOTF 0 frame, so a TV that latched HDR or Dolby Vision on that input leaves it.
- **Dolby Vision:** the `DOVI_OUTPUT_METADATA` property of the patched vc4 kernel module, which sends the Dolby vendor-specific infoframe. The **Standard** transport tunnels Dolby Vision in RGB 8-bit with embedded metadata; **Low Latency** sends YCbCr 4:2:2 12-bit with the low-latency flag set.
- The output format property is created as an atomic-only property by the patched module, so it is invisible to legacy listings. Use `modetest -M vc4 -a -c` to see it.

The infoframes actually being sent can be read from debugfs (`/sys/kernel/debug/dri/N/HDMI-A-n/infoframes/`) or with `GET /api/infoframes`.

## Privilege separation

The daemon runs as `pgenerator`. Privileged actions (configuration writes, network changes, reboots, updates, reading root-only debugfs files) go through `/usr/bin/PGenerator_cmd.pl`, run with `sudo`. The request is a list of base64-encoded words passed on standard input behind `--pg-cmd-stdin`.

## Pattern protocol extensions

Standard Dolby Vision stays wire-compatible with PGenerator 1.6 on port 85. Clients send the same 8-bit `RGB`, `TESTPATTERN` or `TESTTEMPLATE` requests as for 1.6; PGenerator+ converts them to 12-bit Dolby source codes internally and keeps the 8-bit HDMI tunnel. Clients must not send the internal `SOURCE_MAX` operations-file field. `10bit` declarations are still accepted.

A client can show its name in the PGenerator+ status bar by extending the side-effect-free `GETSTATUS` request:

```
GETSTATUS:CLIENTNAME=PerceptualPro
```

PGenerator 1.6 handles this as a normal `GETSTATUS`. PGenerator+ returns the same response and shows the name while the socket is connected. A PGenerator+-only client can send `CLIENTNAME:PerceptualPro` instead. `CLIENT_NAME` and `SOFTWARE` are accepted aliases, `=` may replace `:`, names are limited to 64 safe characters, and commands end with the usual `0x02 0x0d`.

Calman GCI sessions connect on port 2100 and use frames of the form `\x02<TYPE>:<args>\x03`; a session becomes GCI after `INIT:2.0`.

## Measurement

Meter measurements use ArgyllCMS `spotread` (3.5.0, armhf, at `/usr/bin/spotread`) through wrapper scripts (`spotread_wrapper.sh`, `meter_session.sh`, `meter_series.sh`) that keep a meter session open between reads. USB permissions for supported meters come from `/etc/udev/rules.d/99-colorimeter.rules`; no extra drivers are needed.

The LG calibration workers are `meter_lg_autocal.pl` (greyscale and white balance) and `meter_lg_3d_autocal.pl` (3D LUT). The LG TV is controlled through `/usr/sbin/pgenerator-lg` over the webOS websocket API. TV capability profiles, including which picture modes can be calibrated, live under `/usr/share/PGenerator/tv/`.

## Updates

`/usr/sbin/pgenerator-update` checks GitHub Releases, downloads the release's `.tar.gz` overlay, stops the service, extracts it over the root filesystem and restarts. Each overlay is cumulative, so users can skip versions. One-time migrations ship as versioned scripts in `/usr/share/PGenerator/update-migrations.d`: scripts newer than the installed version and no newer than the target run after extraction.

## Configuration

See [Configuration](Configuration) for `/etc/PGenerator/PGenerator.conf`, and [API reference](API-Reference) for the HTTP API.
