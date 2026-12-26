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

Full Auto Cal calibrates greyscale and then colour in one pass. What the colour stage does depends on the signal: a 3D LUT in SDR, a 3D LUT and tone map in HDR10, and a Dolby Vision configuration in Dolby Vision. See [Calibrating colour](Calibrating-Colour#calibrating-colour-on-an-lg-tv).

1. Open the **Calibration** workspace. With the TV connected, an **Auto Cal** series group appears next to Greyscale and Color.
2. Click **Full Auto Cal**.
3. **Display type:** choose the panel technology and the meter profile. This comes first because both change what the meter reads, including the pre-cal readings. The patch size and pattern insertion are then set for you: a 10% window with pattern insertion for OLED, a 10% APL pattern without insertion for LCD.
4. **Picture mode:** choose the mode to calibrate. On 2022 and newer TVs, PGenerator+ switches the TV to it and checks that it took. Older TVs (for example the 2021 C1) cannot be switched or report their picture mode over the network: set the same mode with the remote and tick **The TV is set to this picture mode**.

   ![The Full Auto Cal wizard](images/autocal-wizard.png)

5. **Options:** the **Calibration level** sets how thorough the run is.

   | Level | SDR | HDR10 |
   | --- | --- | --- |
   | **Fast** | Greyscale and a matrix 3D LUT from 5 patches | The same |
   | **Standard** | Fast, plus a fine tune with 36 colours | Fast, plus the Tone Mapping Shadow Fix and a fine tune with 53 colours |
   | **Thorough** | Dark Detail, then a fine tune with 96 colours at 25%, 50% and 75% stimulus | Dark Detail, the Tone Mapping Shadow Fix, then a fine tune with 98 colours from 25% stimulus up to the brightest level the TV can show |
   | **Advanced** | Shows the separate settings below | The same |

   In SDR, Standard takes about 5 minutes longer than Fast, and Thorough about 30 minutes longer than Standard. In HDR10, Standard takes about 20 minutes longer than Fast, and Thorough about 45 minutes longer than Standard. Dolby Vision has two levels, and both include the Tone Mapping Shadow Fix. Thorough also runs Dark Detail, which adds about 20 minutes.

   The separate settings are:
   - **Dark Detail** measures extra patches in the dark end instead of interpolating them. Adds about 20 minutes.
   - **Tone Mapping Shadow Fix** (HDR10) corrects the brightness error the TV's tone mapping adds, from 5% grey up to where its highlight roll-off starts. Adds about 5 minutes. In Dolby Vision it is always on. See [Shadow fix in Dolby Vision](#shadow-fix-in-dolby-vision).
   - **DV patch range** (Dolby Vision only) sets the code range of the calibration patches. See [Dolby Vision patch range](#dolby-vision-patch-range).
   - **3D LUT builder** (HDR10) and **3D LUT profiling** (SDR) set how the 3D LUT is made. **Matrix + Fine tune** is recommended for both, and **Matrix + Thorough fine tune** measures more colours. See [Matrix + Fine tune](#matrix--fine-tune).
     - HDR10 also offers **Matrix only** (5 patches), which is faster and leaves saturated colours dimmer than their target.
     - SDR also offers Matrix only (5), Skeleton (45), Hybrid 3³ (63), Hybrid 5³ (161), Hybrid 9³ (765) and lattice series. Tick **Fine tune after profiling** to add a fine tune to any of these.

     Every choice produces a 17³ or 33³ 3D LUT, depending on what the TV model uses.
6. **Calibration targets:** choose the white point. It starts on the one set in the Calibration workspace. The choices are the same as in the Calibration workspace, including the [alternative white point](Calibration-Settings#alternative-white-point).
7. **What will this display be used for?** This sets the HDMI format the calibration is built on: **PC Monitor** (RGB Full, 10-bit), **TV / Movies** (YCbCr 4:4:4 Limited, 10-bit), **Game Console** (RGB Full, 10-bit), or **Keep current output settings**. Dolby Vision skips this step, because its format is fixed.
8. **Pre-cal report:** PGenerator+ measures the display as it is now, with the output format and white you just chose, for the before side of the report. You can skip this.
9. **Gamma target** (SDR): **BT.1886** for movies and TV in a dim room, **Gamma 2.2** for PC monitors, consoles and brighter rooms, or **sRGB** for desktop work. HDR10 and Dolby Vision have a fixed target.
10. **Reset:** click **Reset**. The picture mode's existing calibration is cleared. PGenerator+ first checks that the TV really is in the chosen picture mode and stops, without writing anything, if it is not. In SDR the wizard also sets contrast to 85 and brightness to 50, and stops if the TV reports something else.
11. **Set the TV:** with the wizard still open, adjust the picture settings the calibration should be built on. See [Recommended settings](Recommended-Settings#lg-tv-picture-settings). In SDR the wizard shows the live luminance of 100% white: set OLED Pixel Brightness (or Backlight) until it reads your target peak. After calibration 100% white usually lands about 15% lower, so set it a little above your goal.
12. **Start:** set the **Target ΔE** and click **Start**. The calibration runs on its own:
    - **Greyscale:** white balance and gamma on 26 points in SDR or 20 in HDR, first the upper range, then the shadows from low to high. The closest result is kept where the target cannot be reached.
    - **Colour:** the profiling patches are measured, then the 3D LUT (or Dolby Vision configuration) is uploaded and verified by the TV. While a 3D LUT is being built, a live cube takes the place of the CIE chart. Small dots are the grid of the LUT on the TV, and a line shows how far the LUT moves each one. Larger dots are the measured colours, with a ring that is green under 1 ΔE 2000, orange under 3 and red beyond. Drag to rotate it and double-click to reset the view.
    - **Tone map** (HDR10), then the Tone Mapping Shadow Fix if you chose it. Dolby Vision runs the shadow fix last.
    - **Fine tune**, if you chose it: colours are measured through the 3D LUT and the LUT is corrected. This is the last step.

    One card shows the whole run: the list of steps, what is being measured, a progress bar and a short note about the step. The charts do not move during the Tone Mapping Shadow Fix; the card shows how each grey measures against its target.
13. **Post-cal report:** the display is measured again, and you can generate a report comparing before and after. An OLED first rests on black for 90 seconds in SDR or 120 seconds in HDR10 and Dolby Vision, and again for 25 seconds between the greyscale and the ColorChecker, because it reads dark greys too bright right after bright patches. The run card counts the time down, and **Start readings now** skips it.
14. **Apply to all inputs:** the calibration belongs to the picture mode on the HDMI input in use. To use it on every input, click **Apply to All Inputs** on the finish screen. The TV copies the picture mode's settings to the same mode on every other input, replacing what they held, and its answer appears next to the button. This works on 2021 and newer TVs. On other sets, open the TV's advanced picture settings for the mode and choose **Apply to all inputs**.

**Stop** ends the run at any time. A run survives reloading the web page, so you can close the browser and check back later. Your browser asks for confirmation before it closes or reloads the page during a run.

## Running one stage

The other buttons in the Auto Cal group run a single stage:

- **Greyscale:** white balance and gamma only. The wizard asks for the display type, the white point, the display use and the gamma target, then the reset, as in Full Auto Cal. There is no pre-cal report and no colour stage.
- **3D LUT:** colour only; greyscale should already be calibrated. Under **Profiling method** you choose how the LUT is made, as in Full Auto Cal, or **Imported .cube** to upload a 3D LUT you already have without measuring. **Export cube size** sets the size of the copy kept for download (17³ or 33³); the TV always gets the size it uses.
- **DV Config** (Dolby Vision, in place of 3D LUT): measures black, white, red, green and blue, and writes the TV's Dolby Vision configuration.
- **Tone Map** (HDR): measures 100% white with a short flash, so the panel does not heat up, and writes the HDR tone map. **Shadow Fix** on the same tab runs the Tone Mapping Shadow Fix on its own, for a picture mode that is already calibrated: it reloads that calibration, measures the 5 to 65% greys, corrects the tone curve and saves it. Allow about 5 to 10 minutes.

To calibrate several picture modes or signal formats in one unattended run, use [Automation](Automation).

## Matrix + Fine tune

Matrix + Fine tune is the default way to build a 3D LUT in SDR and HDR10:

1. White, red, green, blue and black are measured, and a matrix 3D LUT is made from them and loaded on the TV.
2. A set of colours is measured through that LUT: 36 in SDR and 53 in HDR10. They include pale colours, the hues between the primaries, and different brightness levels. In HDR10 red is also read just inside the edge of the P3 gamut, and so is orange in the Thorough set, because some TVs lose a quarter of their brightness in those colours right at the edge.
3. The parts of the LUT that are off are corrected, and the colours that moved are measured again. If the average is still over 0.5 ΔE 2000 or any colour is over 1, a second correction can follow.

A correction is kept only if the average error goes down and the highest does not go up. Greys are not changed, so the greyscale calibration stays as it is.

Allow about 6 minutes in SDR and 10 to 20 minutes in HDR10.

The Thorough fine tune works the same way with 96 colours in SDR and 98 in HDR10, and also covers dim colours. It improves colours between the ones that the ColorChecker and saturation series show. Allow about 40 minutes in SDR or HDR10.

Results on two TVs, as average and highest ΔE 2000 with luminance included:

| TV and signal | Series | Before | Matrix + Fine tune |
| --- | --- | --- | --- |
| LG C2, HDR10 | ColorChecker | Matrix only: 0.74 / 4.26 | 0.42 / 1.04 |
| LG C2, HDR10 | Saturation | Matrix only: 0.81 / 3.23 | 0.41 / 0.93 |
| LG C1, SDR | ColorChecker | Hybrid 3³: 1.00 / 2.53 | 0.47 / 1.66 |
| LG C1, SDR | Saturation | Hybrid 3³: 0.90 / 1.40 | 0.16 / 1.33 |

The Thorough fine tune on an LG C1 in HDR10, measured with the [HDR Content Colours Extended](Measuring-with-a-Meter#colour-series) series:

| Patches | Matrix only | Matrix + Thorough fine tune |
| --- | --- | --- |
| All 118 (white and black are not scored) | 1.12 / 8.10 | 0.50 / 1.36 |
| Skin tones | 0.73 / 1.40 | 0.48 / 0.90 |
| Dim colours | 0.71 / 1.80 | 0.55 / 1.14 |
| Bright colours | 2.97 / 8.10 | 0.76 / 1.36 |

On an LG C2 in HDR10, the HDR Content Colours series measured 0.56 / 1.56 after a Thorough fine tune.

The bright patches of a fine tune leave an OLED reading high near black for a few minutes. Let it rest for about 3 minutes before you measure dark greys.

In HDR10, very bright and fully saturated red can stay off by about 6 ΔE 2000, because the panel cannot make that red bright enough. The ColorChecker and saturation series do not go that bright. Matrix + Fine tune has not been tested on a tandem OLED (LG G5, G6 and the 77 and 83 inch C6).

To run the same correction on a 3D LUT you already have, see [Fine tuning a 3D LUT](LG-TV-Control#fine-tuning-a-3d-lut).

## Shadow fix in Dolby Vision

A Dolby Vision Full Auto Cal ends with the Tone Mapping Shadow Fix, because the TV's own tone mapping can leave the dark and middle greys a few percent off after the greyscale calibration:

1. An OLED rests on black for 2 minutes, so that dark greys read correctly.
2. **Map Mode** is set to Absolute, and the greys from 5% to 65% are measured.
3. The greyscale calibration is corrected and uploaded, and the greys are measured again. **Map Mode** stays on Absolute, which the after readings use too.

It adds about 7 minutes. On an LG C2 in Filmmaker mode the average luminance error of these greys went from 3.2% to 0.4%. If you stop it, the calibrated greyscale from before the fix goes back on the TV.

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
