# Workflows

The things people do with PGenerator+, each as a short list of steps with links to the details.

## Set a display's basic controls by eye

For a quick setup with no meter.

1. Set the signal in [Output settings](Output-Settings).
2. Open **Patterns** and use Black Clipping for brightness, White Clipping for contrast, Color Bars for colour and tint, and Overscan and Sharpness for picture size.

Details: [Diagnostic patterns](Diagnostic-Patterns).

## Use PGenerator+ as the pattern generator for calibration software

For Calman, ColourSpace, HCFR or DisplayCAL on a computer, with the meter on the computer.

1. [Connect](Connecting) the Pi to the same network as the computer.
2. In the software, choose the PGenerator or network pattern source and enter the Pi's address.
3. Calibrate as usual. The software controls the patches, and Calman also controls the signal.

Details: [Calibration software](Calibration-Software).

## Measure and verify a display

To see how accurate a display is, before or after calibrating.

1. Plug a supported meter into the Pi and place it on the screen.
2. In **Calibration**, set the display type, meter profile, patch size and targets.
3. Read a greyscale series, then a colour series.
4. Read the charts, and save a report or export the session.

Details: [Measuring with a meter](Measuring-with-a-Meter), [Calibration settings](Calibration-Settings), [Sessions](Sessions).

## Calibrate a display by hand

For displays without automatic calibration: adjust the display's own controls while watching the readings.

1. Read **Greyscale 2pt** and adjust the display's 2-point white balance until the low and high patches are balanced.
2. Select a patch in an 11-point or 21-point series, start **Continuous** reading, and adjust the display's multi-point white balance and gamma controls for that step.
3. Do the same on a colour series with the display's colour management controls.
4. Read the full series again to check the result.

Details: [Measuring with a meter](Measuring-with-a-Meter#reading-a-series), [Calibrating colour](Calibrating-Colour#calibrating-colour-by-hand).

## Calibrate an LG TV automatically

1. [Pair the TV](LG-TV-Control#pairing) and place the meter.
2. Set the signal to calibrate in [Output settings](Output-Settings).
3. In **Calibration**, click **Full Auto Cal**, choose the picture mode and options, and follow the wizard. It calibrates greyscale, then colour.

Details: [LG Auto Cal](LG-Auto-Cal), [Recommended settings](Recommended-Settings), [Calibrating colour](Calibrating-Colour).

## Calibrate several picture modes or signals in one run

For SDR, HDR10 and Dolby Vision in one unattended batch.

1. Pair the TV. The **Automation** workspace appears.
2. Build a queue with one job for each signal format and picture mode.
3. Click **Run queue** and let it finish.

Details: [Automation](Automation).

## Build a 3D LUT for a video processor or player

For madVR, Resolve, a LUT box, or any device that takes a `.cube`, `.3dl` or `.3dlut`.

1. In **3D LUT**, select a profiling series and measure it.
2. Click **Build 3D LUT** and download the result.
3. To check it, select it as the **Correction LUT** in Calibration and read a colour series with and without it.

Details: [3D LUT](3D-LUT).

## Calibrate a madVR home theatre PC

For a display driven by madVR, measured through madVR itself.

1. On the PC, run madTPG and turn on **LAN Access** in the madVR tray menu.
2. In **Calibration**, set **Patch Generator** to **madTPG (madVR)** and connect to the PC.
3. In **3D LUT**, measure a profiling series and click **Build 3D LUT**.
4. Click **Send to madVR** to load the LUT into madVR.
5. Read a colour series with **Correction LUT** set to **madVR's active 3D LUT** to check it.

Details: [madVR and madTPG](madVR-and-madTPG).

## Profile a computer monitor

To make an ICC profile for Windows, Linux or macOS.

1. Install [ICC Tools](ICC-Tools) on the computer, run the **Patch Companion** and approve it in PGenerator+.
2. Place the meter on the monitor, connected to the Pi.
3. In **Display Profiler**, choose the profile category and settings, then click **Start Profiling**.
4. Download the profile, or use **Install & Apply**.

Details: [Display Profiler](Display-Profiler), [ICC Tools](ICC-Tools).

## Check a computer's colour management

To see whether an installed ICC profile, or madVR, does what it should.

1. In **Calibration**, set **Patch Generator** to the Patch Companion or madTPG.
2. Read a greyscale and a colour series.
3. Change the Companion's **Profile correction** to compare raw output with the corrected output.

Details: [Calibration settings](Calibration-Settings#patch-generators), [ICC Tools](ICC-Tools#check-that-a-profile-works), [madVR and madTPG](madVR-and-madTPG#measuring-through-madvr).

## Make a correction for your colorimeter

To make a colorimeter read a display accurately, using a spectrophotometer as the reference.

1. Plug the reference meter (and for a CCMX, the colorimeter) into the Pi.
2. In **Meter Profiler**, click **Create Profile** and choose CCSS or CCMX.
3. Follow the prompts, then choose the new profile under **Meter Profile** in Calibration.

Details: [Meter profiles](Meter-Profiles#creating-a-profile).

## Back up, update or move to a new image

1. **System → Export System Settings**, or **Backup to USB**.
2. Update with **Software Update**, or flash the new image.
3. **Import System Settings**. A USB backup is restored automatically on the first boot of a freshly flashed Pi.

Details: [System and updates](System-and-Updates).
