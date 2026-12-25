# Measuring with a meter

With a USB meter plugged into the Pi, PGenerator+ measures the display itself: it shows each patch, reads the meter and draws the results in the browser. No computer software is needed. Measurements use ArgyllCMS `spotread`, which is included.

## Supported meters

- Calibrite / X-Rite i1Display Pro, i1Display Pro Plus and ColorMunki Display
- X-Rite i1Pro family
- Datacolor Spyder 5 and SpyderX
- ColorVision Spyder
- Sequel Chroma 5

Plug the meter into any USB port on the Pi. No drivers are needed. The meter's name appears in the status bar at the top of the page once it is detected.

## Before you measure

1. Set the signal you want to measure in [Output settings](Output-Settings).
2. In the **Calibration** workspace, choose the **Display Type** and the **Meter Profile** for your display. See [Meter profiles](Meter-Profiles).
3. Choose the **Patch Size**. OLED and many LCD TVs dim large bright areas, so a 10% window is a common choice.
4. Set the **Targets**: colour space, gamma and white point.

Every setting is explained in [Calibration settings](Calibration-Settings), and [Recommended settings](Recommended-Settings) lists good starting values for SDR, HDR10 and Dolby Vision. To act on what you measure, see [Calibrating colour](Calibrating-Colour).

## Reading a series

1. Under **Series Measurements**, choose **Greyscale** or **Color**, then a series from the list.
2. Click **Read Series**. Each patch is shown and read in turn, and its thumbnail gets a coloured border as it is measured.
3. To read again, click a thumbnail to select that patch, then use **Read Once**, or **Continuous** to keep reading it while you adjust the display. **Read Selection** reads only the patches you have selected. A selected patch stays on the display, also when you open another workspace, until you click its thumbnail again or choose another patch.

**Stop** ends a run. **Clear Chart Data** removes the readings of the current series. To compare a new read with the last one as it runs, turn on [Keep Chart Data When Reading Series](Calibration-Settings#patterns-and-measurement). Each series keeps its own readings, so you can switch between series and come back. Your browser asks for confirmation before it closes or reloads the page during a run.

Opening the Calibration workspace asks whether to continue the last session or start a new one, and the readings are saved on the Pi as a named session. See [Sessions](Sessions).

### Greyscale series

| Series | Use |
| --- | --- |
| Greyscale 2pt | Two-point white balance. Shows the RGB balance of a low and a high patch (30% and 100% by default) while you adjust the display's 2-point controls. **2pt Levels** sets the two patches. |
| Greyscale 11pt, 21pt | Standard greyscale checks in 10% or 5% steps. |
| Greyscale 26pt | The points LG TVs use for SDR calibration. |
| Greyscale HDR 30pt | Greyscale for HDR signals. |
| Greyscale 101pt | Every 1%, for a detailed look at gamma tracking. |

**Use custom greyscale values** lets you change the stimulus sent for each step of the 11-point and 21-point series.

### Colour series

| Series | Patches |
| --- | --- |
| Classic, Classic + Primaries | The 24 ColorChecker Classic colours, optionally with the six 100% primaries and secondaries. |
| HCFR GCD Classic, HCFR GCD + Primaries | The same colours with HCFR's values, for comparing with HCFR. |
| ColorChecker SG, SG Skin Tones | Up to 96 colours, or the 19 skin tones. Colours outside the target colour space are left out. |
| HDR Content Colours, Extended | Up to 50 or 120 colours at the brightness they have in HDR pictures: skin in light and shade, skies, plants, fire and lamps. The extended one adds greys and pale and strong colours at two brightness levels. For HDR10 and absolute Dolby Vision. |
| Sat Sweep | Saturation steps for each primary and secondary. |
| HCFR Constant Luminance Sat Sweep | A saturation sweep that holds each hue's luminance. |
| MacLeod-Boynton series | Special-purpose series for the cone-response observers. They need a spectrophotometer. |

### Custom series

**Custom Series…** in either list opens the series manager. You can create your own greyscale, colour or 3D LUT lattice series, and import patch lists from a CalMAN CSV, a ColourSpace CSV or a CalMAN CCFX file. A custom series is written for one signal mode and range, and is only offered while the Pi is sending that signal, unless you tick **Show all modes & ranges**. An imported Dolby Vision CSV keeps its 12-bit codes, and its xyY or XYZ columns are used as the targets. Series can be exported as CalMAN or ColourSpace CSV.

## Greyscale charts

![Greyscale charts](images/charts-greyscale.png)

- **RGB balance:** how far red, green and blue are from the target white at each step. The bars on the left show the selected patch.
- **ΔE:** the error of each step, with the minimum, average and maximum.
- **Gamma:** the measured gamma at each step against the target. **Per-channel Y** adds a curve for each colour channel.
- **EOTF tracking:** with **Absolute** on, readings on target lie on the dashed line. **Per-channel** and **Log scale** change the view.
- **Luminance:** measured luminance at each step, with the measured peak.

The EOTF and luminance charts have a zoom box around the selected patch, or the last one read while a series runs. The dashed line with the square is the target, and the other line and dot are the measurement.

While a series runs, the charts keep the last reading up until the next one arrives. The patch bar shows the patch being measured.

The panel on the left shows the selected patch: luminance, colour temperature, xy, the code values sent, and the measured and target XYZ.

Options under the charts:

| Option | What it does |
| --- | --- |
| **Grey ref** | How luminance counts in the greyscale ΔE. **Relative Y** judges each patch at its own luminance (colour only). **Absolute Y w/gamma** includes the gamma or EOTF error. **Absolute Y w/o gamma** (default) uses measured luminance but cancels the gamma error. |
| **Grey World** | Reduces the weight of luminance on very dark steps, where ΔE is over-sensitive. |
| **RGB bal** | **Absolute** (default), **Perceptual**, which magnifies errors near black, or **Chromaticity**, which uses linear RGB relative to the target white. |
| **Meter noise** | Draws the meter's repeatability as error bars on the RGB balance chart: from a model of the meter (**Auto**), from repeated reads of the same patch (**Measured**), or **Off**. |
| **Grey ΔE** | The formula: ΔE ITP (default), ΔE 2000, ΔE 94, ΔE 76 (Luv or Lab), ΔE CMC or ΔE 2000 JND. |
| **Separate Luminance Error** | Splits each ΔE bar into its colour part and its luminance part. Available with Grey ref set to Absolute Y w/gamma. |
| **Show above peak** | For HDR readings that roll off into the panel's peak: also plots the steps above the point where the display stops getting brighter. |

## Colour charts

![Colour charts](images/charts-color.png)

- **CIE chromaticity chart:** squares are targets, dots are measurements, and the triangle is the target colour space. Drag to pan, scroll to zoom, double-click to reset. **3D View** adds luminance as height. The checkboxes above the chart show or hide the targets, drop lines, gamut triangle, spectral locus and ΔY rings.
- **RGB and xyY bars** and the detail panel show the selected colour: target and measured xy, luminance, and ΔE. The bars use one fixed scale with marks at 5% and 20%, so a longer bar always means a larger error. When the CIE chart is enlarged, they stay beside it if the window is wide enough.
- **ΔE chart:** the error of every patch. Bars are green under 1, orange under 3 and red above. **Color ΔE** chooses the formula, ΔE 2000 by default.
- **Series Averages** and **Color Readings** list the numbers behind the charts.

### Luminance error

By default the colour ΔE is **chroma only**: each target is compared at the luminance that was measured. Tick **Include luminance error** to count luminance as well. **Separate Luminance Error** then splits each bar into its colour part and its luminance part.

With luminance included, each point on the CIE chart gets a ring for its luminance error (**ΔY rings**):

![Luminance error rings](images/cie-rings.png)

- The arc fills from 12 o'clock as the error grows, and closes at 5 ΔE.
- The colour follows the ΔE chart: green under 1, orange under 3, red above.
- ▲ above the point means brighter than the target, ▼ dimmer.
- Orange and red rings also show the measured ΔY in percent.

The ring grades the luminance error by how visible it is, the same way the ΔE chart does. A dark, saturated colour such as 100% blue can be several percent off in luminance and still be under 1 ΔE.

## Saving results

- **Export CSV** saves the readings of the current series.
- **Generate Report** makes an HTML or PDF report of the series you choose.
- The [Session](Sessions) workspace keeps named sessions you can reopen later, exports everything as an HCFR file, and imports HCFR sessions.

## Checking a correction

To see what a 3D LUT or an ICC profile changes, measure the same series twice:

- **A 3D LUT:** choose it under **Correction LUT**, read the series, and compare with a read taken with **None**.
- **A computer's ICC profile:** set **Patch Generator** to the Patch Companion and change its **Profile correction** between raw output and the active profile.

See [Calibration settings](Calibration-Settings#meter).
