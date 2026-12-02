# LG Auto Cal

LG Auto Cal calibrates an LG TV with no computer involved. The Pi shows the patches, reads your meter and writes the corrections into the TV's picture mode through LG's calibration interface. It works in SDR, HDR10 and Dolby Vision.

## What you need

- An LG TV that supports LG's calibration interface, [paired with PGenerator+](LG-TV-Control) and connected to the Pi over HDMI.
- A supported USB meter on the Pi, with the right [meter profile](Meter-Profiles) selected.
- About an hour for a Full Auto Cal, longer with the optional passes.

## Before you start

- Let the TV warm up for at least 30 minutes.
- Turn off energy saving, automatic brightness and other picture features that change the image on their own.
- Set the Pi's [output](Output-Settings) to the signal you want to calibrate: SDR, HDR10 or Dolby Vision.
- Put the meter on the centre of the screen and keep the room as dark as you can.

## Picture modes that can be calibrated

LG TVs accept calibration only in some picture modes:

| Signal | Picture modes |
| --- | --- |
| SDR | Cinema, Expert (Bright Room), Expert (Dark Room), Filmmaker, Game, Technicolor |
| HDR10 | HDR Cinema, HDR Filmmaker, HDR Game, HDR Technicolor |
| Dolby Vision | Dolby Vision Cinema, Cinema Home, Filmmaker, Game |

Vivid, Standard, Eco, Sports and Personalised cannot hold a calibration, so the Auto Cal wizard does not offer them. Not every TV has every mode.

## Running Full Auto Cal

1. Open the **Calibration** workspace and check the [calibration settings](Calibration-Settings): display type, meter profile, patch size and targets. With the TV connected, an **Auto Cal** series group appears next to Greyscale and Color.
2. Click **Full Auto Cal**. The wizard opens.

   ![The Full Auto Cal wizard](images/autocal-wizard.png)

3. **Picture mode:** choose the mode to calibrate. On 2022 and newer TVs, PGenerator+ switches the TV to it and checks that it took. Older TVs (for example the 2021 C1) cannot be switched or report their picture mode over the network: set the same mode with the remote and tick **The TV is set to this picture mode**.
4. **Options:**
   - **Dark Detail** measures extra patches in the dark end instead of interpolating them. Adds about 20 minutes.
   - **Tone Mapping Shadow Fix** (HDR only) removes lifted shadows that some panels show after an HDR calibration. Adds about 20 minutes.
   - **3D LUT profiling** sets how many colour patches are measured: Matrix (5), Skeleton (45), Hybrid 3³ (63), Hybrid 5³ (161), Hybrid 9³ (765) or a lattice series. More patches take longer and give the 3D LUT more to work with. Every choice produces a 17³ or 33³ 3D LUT, depending on what the TV model uses.
5. **Pre-cal report:** PGenerator+ measures the display as it is now, for the before side of the report. You can skip this.
6. **Reset:** the picture mode's existing calibration is cleared. PGenerator+ first checks that the TV really is in the chosen picture mode and stops, without writing anything, if it is not. After the reset you can adjust TV settings, then click **Continue**.
7. The calibration runs on its own:
   - **Greyscale:** white balance and gamma on 26 points in SDR or 20 in HDR, first the upper range, then the shadows from low to high.
   - **3D LUT:** colour profiling, then a 3D LUT that the TV verifies after upload.
   - **Tone map** (HDR) and the optional passes you chose.
8. **Post-cal report:** the display is measured again, and you can generate a report comparing before and after.

**Stop** ends the run at any time. A run survives reloading the web page, so you can close the browser and check back later.

## Running one stage

The other buttons in the Auto Cal group run a single stage:

- **Greyscale:** white balance and gamma only.
- **3D LUT:** colour only; greyscale should already be calibrated. You choose the profiling method, as in Full Auto Cal, or **Imported .cube** to upload a 3D LUT you already have without measuring. **Export cube size** sets the size of the copy kept for download (17³ or 33³); the TV always gets the size it uses.
- **DV Config** (Dolby Vision, in place of 3D LUT): measures black, white, red, green and blue, and writes the TV's Dolby Vision configuration.
- **Tone Map** (HDR): measures 100% white with a short flash, so the panel does not heat up, and writes the HDR tone map.

To calibrate several picture modes or signal formats in one unattended run, use [Automation](Automation).

## Afterwards

- Every upload is listed under **LG Display → Calibration History**, where you can download it or upload it again. See [LG TV control](LG-TV-Control#calibration-history).
- 3D LUTs also appear in the [3D LUT](3D-LUT) workspace, where you can view and export them.
- Check the result with a few [measurement series](Measuring-with-a-Meter).

If a run stops with an error, the message says which step failed. See [Troubleshooting](Troubleshooting#lg-auto-cal).
