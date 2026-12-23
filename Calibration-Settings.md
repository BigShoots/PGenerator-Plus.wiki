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
| **Keep Chart Data When Reading Series** | Read Series normally clears the chart first. With this on, the existing readings stay and each one is replaced as its patch is read again, so you can compare old and new while the series runs. Auto Cal, Build 3D LUT and Display Profiler series always start from a clear chart. |

### Pattern Insertion

Shows a neutral patch between measurement patches to keep the display's response stable, which matters most on OLED panels. The gear button sets two independent rules, and choosing an OLED display type fills them in for the signal in use:

- **Time:** every so many seconds, show the neutral patch for a duration at a level. On OLED this is 5 seconds at 25%, every 45 seconds in SDR and every 5 seconds in HDR10, HLG and Dolby Vision.
- **Patches:** after every so many patches, show it for a duration at a level. This rule is off in SDR. In the other signal modes it shows 10% for 1 second after every patch.

### Stabilization Pattern

For LCD displays. Keeps a grey patch on the screen between readings so the backlight stays warm and steady. Leave it off on an OLED and use Pattern Insertion there. The gear button sets its **Stimulus** level (25% by default) and **Patch Size** (full field by default).

**Only display measurement patch when being read** keeps the stabilization pattern on the display even when you select a patch thumbnail; the patch itself appears only while it is being read.

## Targets

Targets decide what the readings are compared with. They do not change the signal the Pi sends.

| Setting | What it does |
| --- | --- |
| **Target Colorspace** | **Auto (match signal)**, BT.709, BT.2020, P3-D65 or DCI-P3 (theatrical). |
| **Target Gamma** | The reference curve for greyscale: BT.1886 (2.4), Gamma 2.2, Gamma 2.4, sRGB or ST 2084 (PQ). |
| **White Point** | The white the calibration aims for. See [White point](#white-point). |
| **Target White** | The peak luminance that anchors the top of the target curve. **Use measured** follows the white reading of each series; **Measure** reads white once and keeps that value. |
| **Target Black** | The black level that anchors the bottom of the target curve, set the same way. |

### White point

| Choice | White |
| --- | --- |
| **D65** | The standard for video. |
| **D93 (9300 K)** | The Japanese broadcast white. |
| **D60 (ACES)** | The ACES white. |
| **D50** | The print proofing white. |
| **Alternative (AWP)** | Calculated for your display from its spectral profile. |
| **Measured** | Read from the display: **Measure white** shows a white patch and reads it with the meter. |
| **Custom x / y** | Your own values. |

The gear button next to the list opens the options for the last three. The white you choose is used by LG Auto Cal, [Automation](Automation), the [3D LUT](3D-LUT) builder and the [Display Profiler](Display-Profiler), and the charts and the idle screen show it. The DCI-P3 (theatrical) target keeps its own white.

#### Alternative white point

Two displays can measure exactly the same white and still look different side by side. The CIE 1931 observer, which every meter reports by default, misjudges the narrow-band light that OLED and wide-gamut panels make. An alternative white point is the x and y your display has to measure for its white to look right to a newer observer.

![Alternative white point options](images/white-point.png)

1. Set **White Point** to **Alternative (AWP)** and click the gear button.
2. **Display:** pick the spectral profile for your model. It starts on the meter profile you are using. The result depends on the spectrum, so a profile of a different panel type gives the wrong white. If your model is not listed, click **+** to measure your own panel with a spectrophotometer.
3. **Observer:** CIE 170-2 2° suits most setups. The 10° observers are for large fields of view. Judd-Vos 2° with a reference display gives the classic OLED offset.
4. **Match to:** **D65 daylight** matches the display to daylight itself, which moves the white of every display. **Reference CRT**, or any display in the list, gives the white that looks the same as that display set to D65. Use this to match two screens in the same room.

The target x and y appear in the same panel. The meter keeps reading with the CIE 1931 observer; only the target changes.

### HDR targets

These appear for HDR signals:

- **HDR Roll-off: BT.2390** makes the PQ targets roll off towards the display's peak, as a tone-mapping display does, instead of clipping hard at the peak.
- **Diffuse White** is the HDR reference white used to scale the PQ colour targets. **Auto** follows the luminance of the 50% PQ patch (about 92 cd/m² at 10-bit Limited).
