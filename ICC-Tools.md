# ICC Tools

**PGenerator+ ICC Tools** are the desktop programs that work with PGenerator+ when the display belongs to a computer. They are a separate download for Windows, Linux and macOS.

- **Source and downloads:** [github.com/BigShoots/Pgenerator_Plus_ICC_Tools](https://github.com/BigShoots/Pgenerator_Plus_ICC_Tools)
- **Latest release:** [Pgenerator_Plus_ICC_Tools/releases/latest](https://github.com/BigShoots/Pgenerator_Plus_ICC_Tools/releases/latest)

This page is the user guide for ICC Tools.

## What is in the package

| Program | What it does |
| --- | --- |
| **Patch Companion** | Shows measurement patches on the computer's own screen, under the control of PGenerator+. This lets the meter on the Pi measure a computer display through that computer's graphics card and operating system. |
| **Profile Loader** | Installs an ICC profile, applies it to a display in SDR or HDR, and keeps checking that the display still uses it. |
| **ArgyllCMS tools** (`targen`, `colprof`, `profcheck`) | While the Companion is connected, PGenerator+ hands the heavy work of building a profile to the computer, which is much faster than the Pi. Nothing to set up. |

You need ICC Tools to:

- [build an ICC profile](Display-Profiler) for a computer monitor,
- measure a computer display, or check an installed profile, from the [Calibration](Measuring-with-a-Meter) workspace,
- install a finished profile with one click.

You do not need them for TVs and projectors connected to the Pi's HDMI output.

## Download and install

Use the **Download ICC Tools** button in PGenerator+ (Display Profiler, or the Patch Companion settings in Calibration), or go to the [latest release](https://github.com/BigShoots/Pgenerator_Plus_ICC_Tools/releases/latest).

| File | For |
| --- | --- |
| `PGeneratorPlus-ICC-Tools-Windows-x64.exe` | Windows 10 and 11. Installer with Start Menu entries and an uninstaller. |
| `PGeneratorPlus-ICC-Tools-Portable-Windows-x64.zip` | Windows 10 and 11. Extract and run; nothing is installed. |
| `PGeneratorPlus-ICC-Tools-Linux-x64.zip` | 64-bit Linux with glibc 2.38 or newer. Extract and run. |
| `PGeneratorPlus-ICC-Tools-ArchLinux-x86_64.pkg.tar.zst` | Arch Linux package. Installs under `/opt/pgen-icc-tools`. |
| `PGeneratorPlus-ICC-Tools-macOS-arm64.dmg` | macOS 14 or newer on Apple Silicon. Experimental. |

`SHA256SUMS` in the release lists the checksum of every file.

- **Windows:** the programs are not code-signed, so Windows may show a SmartScreen warning. Choose **More info → Run anyway**.
- **Linux:** if the programs do not start after extracting, run `chmod +x PGenPatchCompanion PGenProfileLoader` once. Keep the bundled `libSDL3.so.0` next to them; it is needed for correct HDR output.
- **macOS:** if the Companion will not open, right-click it in Finder and choose **Open** once.

## Pairing with PGenerator+

The Companion pairs itself the first time it runs:

1. Start **Patch Companion**. It looks for PGenerator+ on the network at `pgenerator.local`.
2. It shows a six-digit code and waits.
3. In the PGenerator+ web interface, the same request and code appear next to the Patch Companion status (in Display Profiler and in the Patch Companion settings in Calibration). Check the code and approve it.
4. The Companion saves the pairing. It does not ask again.

If the Companion cannot find the Pi (more than one PGenerator+ on the network, or a network that blocks `.local` names), give it the address. Either put this line in `PGenPatchCompanion.conf` next to the program:

```ini
SERVER=http://192.168.1.50
```

or start it with `--server=http://192.168.1.50`. An address set this way always wins over discovery.

## Using the Patch Companion

1. For HDR work, turn on HDR in the operating system first.
2. Start the Companion on the display you want to measure. It opens in a movable, resizable window showing a black screen with a white crosshair.
3. Place the meter on the crosshair.
4. Go to the PGenerator+ web interface on another screen or device, and start your measurements.

- **Display mode** is set from PGenerator+: a resizable window that each patch fills, or borderless full screen, where **Patch Size** controls window and APL patterns.
- **F11** switches full screen locally. **Escape** quits.
- The Companion must stay connected for the whole run. PGenerator+ waits until each patch is on screen before it reads the meter. The crosshair comes back when a run finishes or stops.
- HDR10 patches are sent to the display as native 10-bit PQ values with the HDR metadata set in PGenerator+. The Companion adds no tone mapping of its own.
- The web interface tells you when a newer version of ICC Tools is available.

## What you can do with it

### Build a display profile

In **Display Profiler**, choose **PGenerator+ Patch Companion on the target computer** as the patch generator and start profiling. The Companion switches off any profile correction for the run, so the profile describes the display itself. See [Display Profiler](Display-Profiler).

### Install a finished profile

While the Companion is connected, finished builds and the entries in **Profile History** show a green **Install & Apply** button. It sends the profile to the computer and applies it to the display that showed the patches.

### Measure a computer display

In **Calibration**, set **Patch Generator** to **PGenerator+ Patch Companion**. Every single read and series then uses the computer's screen. See [Measuring with a meter](Measuring-with-a-Meter).

### Check that a profile works

**Profile correction** in the Patch Companion settings chooses what happens to each patch before it reaches the display:

| Setting | The patch is |
| --- | --- |
| **Windows profile handling** (the compositor's on Linux) | left to the operating system, so you measure what normal programs show. |
| **No correction (raw output)** | sent unchanged, so you measure the display itself. |
| **Active profile cLUT in Companion** | corrected by the Companion with the active profile's lookup table. |
| **Active profile matrix/TRC fallback** | corrected by the Companion with the profile's matrix and curves, as software without cLUT support would. |

Read a series with **No correction**, then again with the profile active, to see what the profile changes. The profile is read on the computer and never sent to PGenerator+. Do not leave the same correction active in the operating system while the Companion applies it, or it is applied twice.

### Check a 3D LUT

**Correction LUT** in Calibration applies a `.cube` or madVR `.3dlut` from the [LUT library](3D-LUT) to every patch, the way a video renderer does. This needs ICC Tools 1.4.29 or newer.

## Profile Loader

The Profile Loader installs and applies profiles without PGenerator+. It needs no pairing and can keep running when the Companion is closed.

### Windows

1. Run **PGenProfileLoader**. It lives in the notification area.
2. Select the display and choose an ICC or ICM profile.
3. Click **Install and apply**. Windows may ask for administrator permission.
4. Profiles already associated with the display are listed. Select one and click **Set as default** to switch to it. The SDR and HDR defaults are shown separately.
5. Leave **Automatically reapply** on to restore the profile after display, HDR, graphics driver or Windows setting changes, and turn on **Start with Windows** to do that from sign-in.

A green tray icon means the selected profile is the display's active default. Red means the profile is missing, the display is not available, or Windows reports another default. Right-click the icon to reapply.

Applying a profile also turns on **Use my settings for this device** in Windows Color Management. A profile with an MHC2 tag corrects the whole desktop through Windows Advanced Color; an ordinary ICC profile is only used by colour-managed applications. Windows 10 build 20348 or newer is required, and Windows 11 is recommended for HDR.

### Linux

Run **PGenProfileLoader**, pick the display and the profile, and press **Apply to display**. The profile is copied to `~/.local/share/icc` and assigned to the display: through KWin on a KDE Plasma Wayland session, or through colord on other desktops. Turn on HDR for the display before applying an HDR profile.

## Platform notes

**Windows HDR.** Turn on HDR in Windows before starting an HDR profile. Use the **HDR with MHC2** profile category.

**KDE Plasma HDR.** HDR profiles need Plasma 6.7 or newer, a Wayland session and HDR turned on for the display. While an HDR patch is shown, the Companion status in the web interface must report native HDR as active; the run stops rather than measure an SDR conversion. The Linux package includes `reset-hdr-tonemapping.sh`, which puts KWin's HDR peak and brightness overrides back to the display's own values after you have used KDE's HDR calibrator. Run `./reset-hdr-tonemapping.sh --dry-run` first to see what it would change, and do not run it during a measurement.

**macOS.** The build is experimental. HDR patches are shown through Apple's EDR system, which assumes SDR white is 100 cd/m², so keep the display brightness fixed for the whole run. Build macOS profiles with **Calibration with VCGT**; an MHC2-only profile leaves the display uncalibrated on macOS.

## Problems

| Problem | Try |
| --- | --- |
| The web interface says **Companion not connected** | Check the Companion is running and paired, and that the computer and the Pi are on the same network. Set `SERVER=` if `pgenerator.local` does not resolve. |
| No pairing request appears | Open Display Profiler or the Patch Companion settings in Calibration; the request is shown there. |
| Patches look wrong in HDR on Linux | Use the bundled SDL library, not the system one, and check HDR is on for that display. |
| The Loader's tray icon is red | Right-click it and reapply, or open the Windows colour settings from the Loader and check the default profile. |

Report problems with the tools on the [ICC Tools issue tracker](https://github.com/BigShoots/Pgenerator_Plus_ICC_Tools/issues).
