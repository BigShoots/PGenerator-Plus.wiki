# PGenerator+ Wiki

PGenerator+ turns a Raspberry Pi 4 or Raspberry Pi 5 into an HDMI test pattern generator and a display calibration tool. It sends exact SDR, HDR10, HLG and Dolby Vision patterns to your TV or monitor, works as a pattern source for calibration software on your computer, and with a USB meter it can measure and calibrate the display on its own. It can calibrate LG TVs automatically, without a computer.

Everything is controlled from a web page that the Pi serves. You open it in a browser on your phone, tablet or computer.

![The PGenerator+ web interface](images/workspace-output.png)

## Start here

1. [Installation](Installation): download the image, write it to a microSD card or USB drive and boot the Pi.
2. [Connecting to PGenerator+](Connecting): reach the web interface over Ethernet, Wi-Fi or Bluetooth.
3. [Web interface tour](Web-UI-Tour): find your way around the workspaces.
4. [Workflows](Workflows): the common jobs, step by step.

## Common tasks

| I want to... | Read |
| --- | --- |
| Choose the resolution, HDR or Dolby Vision signal | [Output settings](Output-Settings) |
| Use PGenerator+ with Calman, ColourSpace, HCFR or DisplayCAL | [Calibration software](Calibration-Software) |
| Check a TV's basic picture controls by eye | [Diagnostic patterns](Diagnostic-Patterns) |
| Measure my display with a USB meter | [Measuring with a meter](Measuring-with-a-Meter) |
| Calibrate colour: 3D LUT, CMS controls or ICC profile | [Calibrating colour](Calibrating-Colour) |
| Know which settings to use for SDR, HDR10 and Dolby Vision | [Recommended settings](Recommended-Settings) |
| Understand a setting in the Calibration workspace | [Calibration settings](Calibration-Settings) |
| Pick or create the right correction for my meter | [Meter profiles](Meter-Profiles) |
| Pair and control an LG TV | [LG TV control](LG-TV-Control) |
| Calibrate an LG TV automatically | [LG Auto Cal](LG-Auto-Cal) |
| Calibrate several picture modes in one unattended run | [Automation](Automation) |
| Build, view or export a 3D LUT | [3D LUT](3D-LUT) |
| Make an ICC profile for a computer monitor | [Display Profiler](Display-Profiler), [ICC Tools](ICC-Tools) |
| Install the Patch Companion or Profile Loader on a computer | [ICC Tools](ICC-Tools) |
| Measure through madVR, or build and load a madVR 3D LUT | [madVR and madTPG](madVR-and-madTPG) |
| Save, export or import measurements | [Sessions](Sessions) |
| Update PGenerator+ or back up its settings | [System and updates](System-and-Updates) |
| Fix a problem | [Troubleshooting](Troubleshooting) |
| Script it, or understand how it works | [API reference](API-Reference), [Architecture](Architecture), [Configuration](Configuration) |
| Build or change it | [Building from source](Building-from-Source) |

## What you need

- A **Raspberry Pi 4** or **Raspberry Pi 5**, with a power supply rated for it.
- A **microSD card or USB drive** of 8 GB or more.
- An **HDMI cable** to the display, in the HDMI port next to the USB-C power socket (HDMI 0).
- A computer, phone or tablet with a web browser.
- For measuring and Auto Cal: a supported **USB colorimeter or spectrophotometer**. See [Measuring with a meter](Measuring-with-a-Meter).

## About

PGenerator+ is free software under the GNU GPL v3. It is built on [PGenerator](https://github.com/Biasiolo/PGenerator) by Riccardo Biasiotto. Report problems on the [issue tracker](https://github.com/BigShoots/PGenerator-Plus/issues), and get new versions from the [releases page](https://github.com/BigShoots/PGenerator-Plus/releases).
