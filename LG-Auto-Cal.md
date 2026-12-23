# LG Auto Cal

LG Auto Cal calibrates an LG TV with no computer involved. The Pi shows the patches, reads your meter and writes the corrections into the TV's picture mode through LG's calibration interface. It works in SDR, HDR10 and Dolby Vision.

## What you need

- An LG TV that supports LG's calibration interface, [paired with PGenerator+](LG-TV-Control) and connected to the Pi over HDMI.
- A supported USB meter on the Pi, with the right [meter profile](Meter-Profiles) selected.
- About an hour for a Full Auto Cal, longer with the optional passes.

## Before you start

- Let the TV warm up for at least 30 minutes.
- Turn off energy saving, automatic brightness and other picture features that change the image on their own.
- Set the Pi's [output](Output-Settings) to the signal you want to calibrate: SDR, HDR10 or Dolby Vision. See [Recommended settings](Recommended-Settings).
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

Full Auto Cal calibrates greyscale and then colour in one pass. What the colour stage does depends on the signal: a 3D LUT in SDR, a matrix 3D LUT and tone map in HDR10, and a Dolby Vision configuration in Dolby Vision. See [Calibrating colour](Calibrating-Colour#calibrating-colour-on-an-lg-tv).

1. Open the **Calibration** workspace. With the TV connected, an **Auto Cal** series group appears next to Greyscale and Color.
2. Click **Full Auto Cal**.
3. **Display type:** choose the panel technology and the meter profile. This comes first because both change what the meter reads, including the pre-cal readings. The patch size and pattern insertion are then set for you: a 10% window with pattern insertion for OLED, a 10% APL pattern without insertion for LCD.
4. **Picture mode:** choose the mode to calibrate. On 2022 and newer TVs, PGenerator+ switches the TV to it and checks that it took. Older TVs (for example the 2021 C1) cannot be switched or report their picture mode over the network: set the same mode with the remote and tick **The TV is set to this picture mode**.

   ![The Full Auto Cal wizard](images/autocal-wizard.png)

5. **Options:**
   - **Dark Detail** measures extra patches in the dark end instead of interpolating them. Adds about 20 minutes.
   - **Tone Mapping Shadow Fix** (HDR10 only) removes lifted shadows that some panels show after an HDR calibration. Adds about 20 minutes.
   - **DV patch range** (Dolby Vision only) sets the code range of the calibration patches. See [Dolby Vision patch range](#dolby-vision-patch-range).
   - **3D LUT profiling** (SDR) sets how many colour patches are measured: Matrix (5), Skeleton (45), Hybrid 3³ (63, recommended), Hybrid 5³ (161), Hybrid 9³ (765) or a lattice series. More patches take longer and give the 3D LUT more to work with. Every choice produces a 17³ or 33³ 3D LUT, depending on what the TV model uses. HDR10 always uses the 5-patch matrix.
6. **Calibration targets:** choose the white point. The choices are the same as in the Calibration workspace, including the [alternative white point](Calibration-Settings#alternative-white-point).
7. **What will this display be used for?** This sets the HDMI format the calibration is built on: **PC Monitor** (RGB Full, 10-bit), **TV / Movies** (YCbCr 4:4:4 Limited, 10-bit), **Game Console** (RGB Full, 10-bit), or **Keep current output settings**. Dolby Vision skips this step, because its format is fixed.
8. **Pre-cal report:** PGenerator+ measures the display as it is now, with the output format and white you just chose, for the before side of the report. You can skip this.
9. **Gamma target** (SDR): **BT.1886** for movies and TV in a dim room, **Gamma 2.2** for PC monitors, consoles and brighter rooms, or **sRGB** for desktop work. HDR10 and Dolby Vision have a fixed target.
10. **Reset:** click **Reset**. The picture mode's existing calibration is cleared. PGenerator+ first checks that the TV really is in the chosen picture mode and stops, without writing anything, if it is not. In SDR the wizard also sets contrast to 85 and brightness to 50, and stops if the TV reports something else.
11. **Set the TV:** with the wizard still open, adjust the picture settings the calibration should be built on. See [Recommended settings](Recommended-Settings#lg-tv-picture-settings). In SDR the wizard shows the live luminance of 100% white: set OLED Pixel Brightness (or Backlight) until it reads your target peak. After calibration 100% white usually lands about 15% lower, so set it a little above your goal.
12. **Start:** set the **Target ΔE** and click **Start**. The calibration runs on its own:
    - **Greyscale:** white balance and gamma on 26 points in SDR or 20 in HDR, first the upper range, then the shadows from low to high. The closest result is kept where the target cannot be reached.
    - **Colour:** the profiling patches are measured, then the 3D LUT (or Dolby Vision configuration) is uploaded and verified by the TV.
    - **Tone map** (HDR10) and the optional passes you chose. While the Tone Mapping Shadow Fix runs, the charts do not move. A panel under the progress bar shows the step it is on and how each shadow grey measures against its target.
    - **Tandem OLED correction** (HDR10 on the LG G5, G6 and the 77 and 83 inch C6): once everything else is on the TV, 12 colours are measured through the 3D LUT, the LUT is corrected and the colours are measured again. The new LUT is kept only if it measures better. Adds about 5 to 10 minutes.
13. **Post-cal report:** the display is measured again, and you can generate a report comparing before and after.
14. **Apply to all inputs:** the calibration belongs to the picture mode on the HDMI input in use. To use it on every input, click **Apply to All Inputs** on the finish screen. The TV copies the picture mode's settings to the same mode on every other input, replacing what they held, and its answer appears next to the button. This works on 2021 and newer TVs. On other sets, open the TV's advanced picture settings for the mode and choose **Apply to all inputs**.

**Stop** ends the run at any time. A run survives reloading the web page, so you can close the browser and check back later. Your browser asks for confirmation before it closes or reloads the page during a run.

## Running one stage

The other buttons in the Auto Cal group run a single stage:

- **Greyscale:** white balance and gamma only. The wizard asks for the display type, the white point, the display use and the gamma target, then the reset, as in Full Auto Cal. There is no pre-cal report and no colour stage.
- **3D LUT:** colour only; greyscale should already be calibrated. You choose the profiling method, as in Full Auto Cal, or **Imported .cube** to upload a 3D LUT you already have without measuring. **Export cube size** sets the size of the copy kept for download (17³ or 33³); the TV always gets the size it uses.
- **DV Config** (Dolby Vision, in place of 3D LUT): measures black, white, red, green and blue, and writes the TV's Dolby Vision configuration.
- **Tone Map** (HDR): measures 100% white with a short flash, so the panel does not heat up, and writes the HDR tone map. **Shadow Fix** on the same tab runs the Tone Mapping Shadow Fix on its own, for a picture mode that is already calibrated: it reloads that calibration, measures the 5 to 65% greys, trims the tone curve and saves it. Allow 20 to 30 minutes.

To calibrate several picture modes or signal formats in one unattended run, use [Automation](Automation).

## Dolby Vision patch range

Dolby Vision patches are 12-bit codes, and TVs differ in the range they expect while they are being calibrated. **DV patch range** appears in the Auto Cal group and in the Full Auto Cal options when the signal is Dolby Vision:

- **Auto** (default) measures the TV at the start of each greyscale Auto Cal. If the reading is unclear and this TV has no earlier result, it uses full range on 2026 LG TVs and legal range on all others.
- **Legal (256-3760)** and **Full (0-4095)** set the range yourself.
- **Detect** measures the range now, without an Auto Cal. The result is kept for this TV and its firmware version.

The setting applies while **Map Mode** is Relative, including to patches and series you read by hand. Absolute mode, and the pre-cal and post-cal reports, always use legal range.

## Afterwards

- Every upload is listed under **LG Display → Calibration History**, where you can download it or upload it again. See [LG TV control](LG-TV-Control#calibration-history).
- 3D LUTs also appear in the [3D LUT](3D-LUT) workspace, where you can view and export them.
- Check the result with a few [measurement series](Measuring-with-a-Meter).
- If colours are still off, [fine tune the 3D LUT](LG-TV-Control#fine-tuning-a-3d-lut).

If a run stops with an error, the message says which step failed. See [Troubleshooting](Troubleshooting#lg-auto-cal).
