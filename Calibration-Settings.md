# Calibration settings

Every setting at the top of the **Calibration** workspace, in the order it appears. These settings apply to single reads, measurement series, the 3D LUT and Display Profiler runs, and LG Auto Cal. For how to take measurements, see [Measuring with a meter](Measuring-with-a-Meter).

![Calibration settings](images/workspace-calibration.png)

## Meter

| Setting | What it does |
| --- | --- |
| **Meter** | The meter to use, when more than one is connected. |
| **Meter Settings** (gear button) | Opens the **Low Light Handler**, below. |
| **Display Type** | The panel technology: WOLED, QD-OLED, LCD types, projector and so on. It sets the defaults for OLED window size and pattern insertion. Choosing a type also resets **Meter Profile** to that technology's built-in profile. Each type is marked as a refresh or non-refresh display. |
| **Meter Profile (CCSS / CCMX)** | The correction for your meter on this display. **Auto** uses the built-in profile for the display type; **No Correction** uses the meter's native response. See [Meter profiles](Meter-Profiles). A SpyderX can use matching CCMX profiles but not CCSS profiles. |
| **Patch Generator** | Where the patches are shown. See [Patch generators](#patch-generators). |
| **Correction LUT** | Applies a `.cube` or madVR `.3dlut` from the LUT library to every measurement patch, the way a video renderer does. Measure a series with **None**, then again with the LUT, to see what it changes. Auto Cal, display profiling and Build 3D LUT always measure without it. Import LUTs in the [3D LUT](3D-LUT) workspace. |

If the meter stops responding, **Reset USB** appears next to the meter list and restarts its USB connection.

### Low Light Handler

Dark patches are noisy on most meters. With the Low Light Handler on, patches whose expected luminance is below the **Trigger** (5 cd/m² by default) are read 2, 3 or 5 times and averaged.

### Patch generators

| Generator | Patches are shown by | Use it for |
| --- | --- | --- |
| **PGenerator+ output** | The Pi's HDMI output | TVs, projectors and anything connected to the Pi. |
| **PGenerator+ Patch Companion** | An app on a computer, on that computer's screen | Measuring a computer display through its own operating system colour pipeline and ICC profile. See [ICC Tools](ICC-Tools). |
| **madTPG (madVR)** | madVR's test pattern generator on a Windows PC | Measuring through madVR's processing, for example to check a madVR 3D LUT. See [madVR and madTPG](madVR-and-madTPG). |

**Patch Companion settings**

- **Display mode:** a resizable window that each patch fills, or borderless full screen with a set patch size.
- **Profile correction:** how the Companion treats the computer's display profile: leave it to the operating system, apply no correction (raw output), apply the active profile's cLUT itself, or apply its matrix/TRC fallback.
- **Download ICC Tools** opens the release page with the Companion for your computer. The Companion finds PGenerator+ on the network and asks you to approve it the first time it connects.

**madTPG settings**

Enter the **madVR PC address** and click **Connect**. On the madVR PC, run madTPG and turn on **LAN Access** in the madVR tray menu. **Fullscreen** and **Window** switch madTPG's window from here. madVR maps the levels and, for HDR10 patches, switches madTPG to HDR. With madTPG selected, **Correction LUT** also offers **madVR's active 3D LUT**. The full guide is in [madVR and madTPG](madVR-and-madTPG).

## Patterns and measurement

| Setting | What it does |
| --- | --- |
| **Patch Size** | A window of 2%, 5%, 10%, 18%, 25%, 50% or 75% of the screen, or 100% full field. The **APL** choices add a background so the average picture level stays at 5%, 10%, 18%, 25% or 50%. |
| **Pattern Delay** | Seconds to wait after a new patch appears, before the meter delay starts. Increase it for displays that settle slowly. |
| **Meter Delay** | Seconds to wait before each meter reading. |
| **Observer** | The CIE observer used for new readings and for the chromaticity chart. CIE 1931 2° is the standard for display calibration and works with every meter. The 10°, CIE 170-2 and MacLeod-Boynton observers need a spectrophotometer. Readings already taken are not converted. |
| **Refresh Rate** | The display refresh rate the meter synchronises to: **Auto** (the meter detects it), **Match Display Setting**, or a fixed rate from 23.976 to 120 Hz. |
| **Series Complete Beep** | Beeps when a series you started with Read Series or Read Selection finishes. |

### Pattern Insertion

Shows a neutral patch between measurement patches to keep the display's response stable, which matters most on OLED panels. The gear button sets two independent rules:

- **Time:** every so many seconds (45 by default) show the neutral patch for a duration (5 seconds) at a level (25%).
- **Patches:** after every so many patches (1 by default) show it for a duration (1 second) at a level (10%).

### Stabilization Pattern

Keeps a neutral pattern on the display whenever no measurement patch is showing, so the panel is in the same state at the start of every read. The gear button sets its **Stimulus** level (25% by default) and **Patch Size** (full field by default).

**Only display measurement patch when being read** keeps the stabilization pattern on the display even when you select a patch thumbnail; the patch itself appears only while it is being read.

## Targets

Targets decide what the readings are compared with. They do not change the signal the Pi sends.

| Setting | What it does |
| --- | --- |
| **Target Colorspace** | **Auto (match signal)**, BT.709, BT.2020, DCI-P3 / D65 or DCI-P3 / DCI. |
| **Target Gamma** | The reference curve for greyscale: BT.1886 (2.4), Gamma 2.2, Gamma 2.4, sRGB or ST 2084 (PQ). |
| **White Point: Custom D65** | Replaces the D65 white target with your own **Target White x / y**, typed in or taken from a measurement. |
| **Target White** | The peak luminance that anchors the top of the target curve. **Use measured** follows the white reading of each series; **Measure** reads white once and keeps that value. |
| **Target Black** | The black level that anchors the bottom of the target curve, set the same way. |

### HDR targets

These appear for HDR signals:

- **HDR Roll-off: BT.2390** makes the PQ targets roll off towards the display's peak, as a tone-mapping display does, instead of clipping hard at the peak.
- **Diffuse White** is the HDR reference white used to scale the PQ colour targets. **Auto** follows the luminance of the 50% PQ patch (about 92 cd/m² at 10-bit Limited).
