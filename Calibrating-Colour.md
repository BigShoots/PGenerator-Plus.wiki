# Calibrating colour

Greyscale calibration makes every shade of grey neutral and the right brightness. Colour calibration then makes the colours themselves land on target: the primaries (red, green, blue), the secondaries (cyan, magenta, yellow) and everything between them, at every saturation and brightness.

Calibrate greyscale first. Colour corrections are built on top of it, and a 3D LUT made on an uncalibrated greyscale has to fix both at once.

## Which method to use

| Display | Method | Page |
| --- | --- | --- |
| LG TV with calibration support | A 3D LUT, measured and uploaded to the TV automatically | [LG Auto Cal](LG-Auto-Cal) |
| Any display fed by a video processor, madVR or a LUT box | A 3D LUT you build here and load into that device | [3D LUT](3D-LUT) |
| Computer monitor | An ICC profile | [Display Profiler](Display-Profiler) |
| Any other TV or projector | The display's own colour management (CMS) controls, adjusted by hand while PGenerator+ measures | [Below](#calibrating-colour-by-hand) |

## Step 1: Measure where you are

Before changing anything, read two colour series in the **Calibration** workspace. See [Measuring with a meter](Measuring-with-a-Meter#colour-charts).

- **Classic + Primaries (30):** the ColorChecker colours plus the six fully saturated colours. This shows overall accuracy with real-world colours such as skin tones.
- **Sat Sweep (24):** each primary and secondary at increasing saturation. This shows whether errors grow towards the edge of the gamut.

Set the **Target Colorspace** to what the content uses: BT.709 for SDR, and P3-D65 for most HDR10 and Dolby Vision content (which is sent in a BT.2020 container). See [Recommended settings](Recommended-Settings).

![Colour charts](images/charts-color.png)

How to read the result:

- **On the CIE chart**, each square is a target and each dot is a measurement. A dot pulled towards white means the colour is under-saturated; pushed outwards, over-saturated; moved around the triangle, the hue is wrong.
- **ΔE** is the visible size of each error. Under 1 is invisible, under 3 is hard to see in normal viewing, and larger errors show.
- By default ΔE is **chroma only**. Tick **Include luminance error** to see whether colours are also too bright or too dim; the rings on the CIE chart show this for each colour.

If the average is already low, there may be nothing to gain from a colour calibration.

## Calibrating colour on an LG TV

LG Auto Cal does this for you after greyscale, in a way that depends on the signal:

| Signal | What Auto Cal does for colour |
| --- | --- |
| **SDR** | Measures 5 patches, uploads a matrix 3D LUT for BT.709, then measures 36 colours through it and corrects the LUT. Larger profiling series are available too. |
| **HDR10** | Measures white, red, green, blue and black, uploads a matrix 3D LUT that maps the panel to the P3 target, then the tone map. It then measures 50 colours through the LUT and corrects it. |
| **Dolby Vision** | Measures black, white, red, green and blue, and uploads a Dolby Vision configuration with the panel's real primaries. The TV's Dolby Vision engine does the rest. |

**Full Auto Cal** runs greyscale and colour in one pass. To redo only the colour stage, use **3D LUT** (or **DV Config**) in the Auto Cal group. The recommended method is [Matrix + Fine tune](LG-Auto-Cal#matrix--fine-tune). In SDR you can choose a profiling series instead, from Skeleton (45 patches) to Hybrid 9³ (765 patches), and fine tune the result. To improve a 3D LUT you already have, [fine tune it](LG-TV-Control#fine-tuning-a-3d-lut).

See [LG Auto Cal](LG-Auto-Cal).

## Calibrating colour with a 3D LUT on other devices

If the signal passes through something that can apply a 3D LUT (madVR, a Lumagen or other video processor, a LUT box, or Resolve for a grading monitor):

1. Calibrate greyscale with the display's controls as far as you can.
2. In the **3D LUT** workspace, select a profiling series, measure it and click **Build 3D LUT**.
3. Download the LUT as `.cube`, `.3dl` or `.3dlut` and load it into the device.
4. Check it: in Calibration, select the LUT under **Correction LUT** and read the colour series again. The patches are sent through the LUT, as the device will send them.

For madVR, PGenerator+ can measure through madVR itself and load the LUT into it for you. See [madVR and madTPG](madVR-and-madTPG).

See [3D LUT](3D-LUT).

## Calibrating colour by hand

Most TVs and projectors have a colour management system (CMS) with controls for each primary and secondary, usually named hue, saturation and luminance (or brightness). PGenerator+ shows the colour and measures it while you turn the controls with the remote.

1. Finish greyscale and set the display's colour gamut option to the mode meant for calibration (often called Auto or Normal, not Wide or Native).
2. In **Calibration**, choose the **Color** series **Classic + Primaries (30)** and read it once.
3. Click the **100% Red** thumbnail and click **Continuous**. The detail panel and the CIE chart now update every few seconds.
4. In the TV's CMS, adjust red:
   - **Hue** moves the dot around the triangle. Bring it onto the line from white to the target.
   - **Saturation** moves the dot towards or away from white. Bring it onto the target square.
   - **Luminance** changes the brightness. Tick **Include luminance error** and adjust until ΔY is near zero.
5. Repeat for green, blue, cyan, magenta and yellow. Stop Continuous between colours.
6. Read the whole series again, and then the saturation sweep.

Things to know:

- Adjusting at 100% saturation can make less saturated colours worse on some displays. Check the saturation sweep and ColorChecker afterwards, and if they got worse, adjust at 75% saturation instead (select a 75% patch in the Sat Sweep).
- A display cannot show colours outside its own gamut. If a primary cannot reach its target, bring the hue onto the line and leave the saturation at its best.
- Changing a colour's luminance by a lot affects white balance. Read greyscale again at the end.

## Calibrating a computer monitor

A computer corrects colour with an ICC profile rather than display controls. The **Display Profiler** measures the monitor and builds one, including calibration curves for greyscale. It needs [ICC Tools](ICC-Tools) on the computer. See [Display Profiler](Display-Profiler).

## Step 3: Verify

Read the ColorChecker and saturation sweep again and compare with the first reads. **Generate Report** saves the readings as a report. Full Auto Cal and [Automation](Automation) make a before-and-after report themselves when you include the before and after readings.

As a guide, the default quality limits in Automation for an SDR calibration are an average ΔE of 2 and a maximum of 3 for greyscale, ColorChecker and saturation sweep. A good calibration is usually well under that.
