# Display Profiler

The **Display Profiler** makes an ICC profile for a computer monitor or a TV used as one. It measures the display with the meter on the Pi, builds the profile on the Pi with ArgyllCMS, and lets you download it or install it on the computer.

![Display Profiler](images/workspace-icc-profile.png)

## What you need

- A supported USB meter on the Pi, placed on the display being profiled.
- For a computer display: the **PGenerator+ Patch Companion** running on that computer. It is part of [ICC Tools](ICC-Tools), a separate download for Windows, Linux and macOS: click **Download ICC Tools**, or get it from the [ICC Tools releases](https://github.com/BigShoots/Pgenerator_Plus_ICC_Tools/releases/latest). It finds PGenerator+ on the network, and you approve it in the web interface the first time it connects. See [ICC Tools](ICC-Tools#pairing-with-pgenerator).

## Step by step

### 1. Profile

| Setting | Choices |
| --- | --- |
| **Profile name** | The name the operating system shows for the profile. |
| **Profile category** | See [Profile categories](#profile-categories). |
| **Target response curve** | For SDR profiles with calibration: **sRGB** for a normal desktop, **Gamma 2.2**, **Gamma 2.4** for a dark room, or **BT.1886**, which uses the measured black and white levels. |
| **Algorithm type** | See [Algorithm types](#algorithm-types). |
| **Table resolution** | Low, Medium, High or Ultra: the detail of the lookup table or curves in the profile. It does not change how many patches are measured, and you can rebuild a finished run at another resolution without measuring again. |
| **Measurement deviation (%)** | How much noise to expect in the readings. Lower fits the measurements more tightly; higher smooths noisy data. The default is 0.50%. |
| **Calibration** | **Calibration with VCGT** for an uncalibrated display where the operating system loads video card curves. **Calibration without VCGT** builds the correction into the profile (MHC2 on Windows). **No calibration** for a TV or display that is already calibrated internally. |
| **ICC format and CICP** | **Automatic** uses ICC v4.4 with CICP for KDE HDR and ICC v2.2 otherwise. For v4.4 you can set the four CICP code points (primaries, transfer, matrix, range). |

With calibration on, the profile brings white and the greys to the [white point](Calibration-Settings#white-point) set in Calibration, D65 by default.

For HDR cLUT profiles, **B2A cLUT cube** sets the size of the inverse table: 33³, or 65³ for more detail at a much longer build time.

### 2. Patch generator

- **PGenerator+ Patch Companion on the target computer** (recommended) shows each patch on the computer's own screen, so the measurements include its graphics card and operating system. Choose a **Companion display mode**: a resizable window that each patch fills, or borderless full screen with a set patch size.
- **PGenerator+ HDMI output** shows the patches from the Pi. Connect the Pi to the display and switch the display to that input. This measures the Pi's output only, not a computer's colour pipeline.

Profile builds always measure the uncorrected display: the Companion switches off profile correction for the whole run.

**Input-switch delay** gives you time to switch the display's input before measuring starts.

### 3. Profiling test targets

Choose a **Preset** for the number of patches: Small, Medium (425 patches) or Large. Simple displays profile well with a few hundred patches; displays that need a detailed cLUT profile benefit from 500 to 3000.

**Options** opens the details: the number of white, black, grey and single-channel patches, cube and surface steps, and how strongly patches are concentrated near the neutral axis and in dark colours. Changing any of them switches the preset to Custom. **Auto-optimize from a 34-patch display pre-read** measures 34 patches first and uses them to place the rest where the display needs them.

### 4. Meter

Confirm the **Display type** and **Meter profile** for the display. **Pattern insertion** uses the timing set in [Calibration settings](Calibration-Settings#pattern-insertion).

### 5. Review and build

Check the summary, then click **Start Profiling**. The patches are measured, then the profile is built. If readings from a previous run can be reused, PGenerator+ asks whether to reuse them or measure again. **Rebuild Last Run** builds another profile from the same readings, for example at another table resolution.

## Profile History

Finished profiles are kept under **Profile History**:

- **Download Profile** saves the ICC file.
- **Install & Apply** installs it on the computer running the Patch Companion and applies it to that display. On Windows, the Companion's Profile Loader also turns on **Use my settings for this device** in Color Management.
- **Profile Check** shows how well the profile fits the measurements: average, median, 95th percentile and peak ΔE, and the patches with the largest errors.
- Windows HDR cLUT profiles can be **fine-tuned** with extra measurement passes. A fine tune or a closed-loop refinement keeps the white point the profile was made for, whatever the White Point setting is now.
- A profile can be turned into a 3D LUT, which then appears in the [3D LUT](3D-LUT) workspace.

## Profile categories

| Category | For | Install |
| --- | --- | --- |
| **SDR** | A standard ICC profile for Linux, Windows, macOS and any colour-managed software. It does not correct unmanaged desktop output. | The usual way for your operating system. |
| **SDR with MHC2** | Windows Advanced Color (Windows 10 version 2004 or newer), or KDE Plasma 6.5.3+ on Wayland. A measured matrix and curves correct the whole desktop. | Windows: Settings → System → Display → Color profile. |
| **HDR** | HDR without MHC2, where the compositor applies the full profile: KDE Plasma 6.7+ on Wayland with HDR on. | Plasma: turn on HDR and select the file as the display's HDR ICC profile. |
| **HDR with MHC2** | Windows Advanced Color with HDR on, or KDE Plasma 6.7+. | Windows: turn on HDR, then Settings → System → Display → Color profile. Do not use the old Color Management dialog for HDR. |

## Algorithm types

| Algorithm | Notes |
| --- | --- |
| **XYZ cLUT + matrix** (recommended) | A detailed lookup table, plus matrix tags as a fallback for software without cLUT support. |
| **XYZ cLUT only**, **Lab cLUT only** | Lookup table without the matrix fallback. Mainly for testing. Not available for MHC2 categories. |
| **Shaper + matrix** | A curve per channel and a 3×3 matrix. Compact and widely compatible; good for displays whose channels behave independently. |
| **Single shaper + matrix** | One shared curve and a matrix. Keeps greys neutral but cannot model different channel responses. |
| **Gamma + matrix**, **Single gamma + matrix** | A simple gamma value per channel, or one shared value. Smallest and most compatible, least flexible. |
| **Matrix only** | A matrix with no curves, for a signal path that is already linear. Not available for MHC2 categories. |

## Checking the result

To verify a profile, measure a series in the **Calibration** workspace with **Patch Generator** set to the Patch Companion, and **Target Gamma** set to the curve you profiled to. See [Measuring with a meter](Measuring-with-a-Meter#checking-a-correction).
