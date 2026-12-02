# Building from source

Most people never need this: the [release image](Installation) and [over-the-air updates](System-and-Updates#software-update) contain everything. This page is for developers.

## What is in the repository

| Path | Contents |
| --- | --- |
| `usr/`, `etc/`, `var/`, `lib/` | The runtime that is laid over the operating system: the Perl daemon, web interface, meter and LG calibration workers, CCSS profiles, init scripts and configuration. |
| `src/pattern_generator/` | The `PGeneratord` renderer, an openFrameworks application. |
| `src/ofxRPI4Window/` | The DRM/KMS window addon for the older Pi 4 BiasiLinux image (kernel 5.10). |
| `src/ofxRPI4Window-pi5/` | The DRM/KMS window addon for the Bookworm image (vc4 on kernel 6.12). |
| `src/lut_solver/` | The 3D LUT solver. |
| `src/PGeneratorDisplayMirror.c` | A standalone display mirror utility. |
| `docs/` | Design notes, such as the [calibration maths architecture](https://github.com/BigShoots/PGenerator-Plus/blob/main/docs/calibration-math-architecture.md). |

Release images are built by laying this runtime over the previous release image, together with per-target hardware overlays (renderer binaries, the patched vc4 kernel module, DRM helpers and CEC tools). Those overlays and the release build scripts are maintained separately and are not part of a public checkout.

## Building the renderer

The renderer is built natively on a Raspberry Pi, against openFrameworks 0.11.2 patched for the DRM/KMS window addon.

1. Install openFrameworks on the Pi and add the addon that matches the image (`ofxRPI4Window-pi5` for Bookworm) under `openFrameworks/addons/`.
2. Install the development packages: DRM, GBM, EGL/GLES, GStreamer 1.0 (the real system packages; stub `.pc` files will not work), Boost filesystem, FreeImage, Cairo, curl, fontconfig and uriparser.
3. Build:

   ```bash
   cd src/pattern_generator
   make
   ```

4. Install the binary as both renderers and restart the service:

   ```bash
   sudo cp bin/pattern_generator /usr/sbin/PGeneratord
   sudo cp bin/pattern_generator /usr/sbin/PGeneratord.dv
   sudo systemctl restart PGenerator
   ```

After any renderer change, check that the HDR metadata and connector properties survive pattern changes: the renderer is the only thing that keeps them correct on Bookworm. `updateHDR_Infoframe()` must keep reading the configuration file on every call.

## Trying runtime changes

Changes to the Perl, HTML and JavaScript runtime need no build. Copy the changed files to the same paths on the Pi, check Perl files first with `perl -c`, and restart with `sudo systemctl restart PGenerator`. The web page is assembled once at start-up, so HTML and JavaScript changes also need the restart.

A restart drops the LG TV connection: reconnect it from the **LG Display** workspace afterwards.

## OTA payloads

An OTA release asset is a `.tar.gz` of the runtime tree in filesystem layout, extracted over `/`. Each one must be cumulative, built from the full current tree, because the updater installs only the latest release. One-time changes for users who skip versions go in versioned scripts under `usr/share/PGenerator/update-migrations.d`. See [Architecture](Architecture#updates).
