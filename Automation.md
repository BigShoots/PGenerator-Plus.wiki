# Automation

Automation runs several LG calibrations one after another without you at the screen. Each job calibrates one picture mode in one signal format, for example SDR Filmmaker, then HDR10 Filmmaker, then Dolby Vision Cinema. PGenerator+ switches the signal and the picture mode, measures, calibrates, and keeps the results of every job.

The **Automation** workspace appears once an LG TV is connected. See [LG TV control](LG-TV-Control).

![The Automation workspace](images/automation.png)

## How it is organised

- A **job** (or queue item) is one calibration: a signal format, a picture mode and all the settings for it.
- A **queue** is a list of jobs that run in order. You can keep several queues.
- A **recipe** is a saved job you can add to any queue. Editing a recipe does not change jobs already in a queue.

The tabs are **Queue**, **Saved Recipes**, **Live Run** and **History**.

## Building a queue

1. On the **Queue** tab, click **+ New queue** and name it, or use the selected queue.
2. Click **+ Add job**, or **Add from saved recipe**.
3. Fill in the job (below) and click **Add to Queue**. Tick **Also Save as a Recipe** to keep it for other queues.
4. Add more jobs. Drag a job's handle to reorder it.
5. Click **Save queue**.

Later jobs in the same picture mode replace its settings and calibration. Earlier results stay in the history.

## Job settings

![Job settings](images/automation-job.png)

At the top, give the job a **Job name** and choose the **Signal format** (SDR, HDR10, HLG or Dolby Vision) and **Picture mode**. **TV compatibility** must be checked before a job can be saved: with the TV connected, click **Check TV compatibility** so PGenerator+ knows which controls this TV allows in that mode.

### 1. Workflow

| Option | What it does |
| --- | --- |
| **Before Readings** | Measures the display before calibrating, with this job's settings. |
| **AutoCal** | Greyscale, then a 3D LUT (or the Dolby Vision panel configuration). |
| **Apply to All Inputs** | Afterwards, copies the picture mode's settings to the same mode on every input. |
| **After Readings** | Measures the final result and checks it against the quality limits. An OLED first rests on black for 90 seconds in SDR or 120 seconds in HDR10 and Dolby Vision, and again for 25 seconds between the greyscale and the ColorChecker, unless the job's settle time is 0. |
| **Measurement Sweeps** | Which series to measure before and after: Greyscale (21 points), ColorChecker (30 patches), Saturation (24 patches). |
| **Switch off panel protection (TPC/GSR) while measuring** | Stops the OLED's static-brightness limiter dimming long test patterns. Sent to 2020 and newer LG OLEDs, and switched back on when the run ends. |
| **Calibration level** | Fast, Standard, Thorough or Advanced, as in the [Auto Cal wizard](LG-Auto-Cal#running-full-auto-cal). Advanced shows the options below. |
| **Dark Detail** | Measures extra shadow patches between the standard greyscale points. Adds about 20 minutes. |
| **Tone Mapping Shadow Fix** | HDR10. Corrects the brightness error the TV's tone mapping adds, from 5% grey up to the highlight roll-off. Adds about 5 minutes. Dolby Vision jobs [always run it](LG-Auto-Cal#shadow-fix-in-dolby-vision), which adds about 7 minutes. |
| **3D LUT builder** | HDR10 only. [Matrix + Fine tune](LG-Auto-Cal#matrix--fine-tune) (recommended, adds 10 to 20 minutes), Matrix + Thorough fine tune (adds about 40 minutes) or Matrix only (5 patches). |
| **3D LUT profiling** | SDR only. Matrix + Fine tune (recommended), Matrix + Thorough fine tune, Matrix only (5), Skeleton (45), Hybrid 3³ (63), Hybrid 5³ (161), Hybrid 9³ (765), or a lattice of 27, 125 or 729 patches. |
| **Fine tune after profiling** | SDR only. Measures 36 colours through the LUT made by the chosen profiling series and corrects it. Adds about 5 to 20 minutes. |

### 2. Display Use Case

Sets the output for the job: **PC Monitor** (RGB Full, 10-bit), **TV / Movies** (YCbCr 4:4:4 Limited, 10-bit), **Game Console** (RGB Full, 10-bit), or **Keep this job's output settings**.

### 3. Display Type and Meter Profile

The panel technology and the [meter profile](Meter-Profiles) for this job. They are copied into the job, so later changes in the Calibration workspace do not affect the queue.

### Targets

- **Gamma / transfer function:** BT.1886 (2.4) for TV and movies, Gamma 2.2 for PC and console, sRGB for a desktop, Gamma 2.4, ST 2084 (PQ) or HLG.
- **Target gamut:** BT.709, P3-D65 or BT.2020.
- **Target White Point:** D65, D93, D60, D50, Alternative (AWP), Measured, the one set on the Calibration page, or your own x and y. See [White point](Calibration-Settings#white-point).

### TV Settings and 100% White Luminance

A job can pin the TV's picture controls. Pinned values are checked before readings and applied again after the calibration reset. New jobs start with reference defaults for the picture mode; **Use TV Settings** copies the TV's current values instead, and **Restore Reference Defaults** goes back. Only ticked controls are applied. Energy saving and AI picture features are switched off where the TV allows it, unless you pin them otherwise.

Panel light (Backlight or OLED Brightness) follows one of two policies:

- **Fixed Backlight / OLED Brightness:** set a value from 0 to 100. Its 100% white is measured at run time and used for the greyscale calibration.
- **Target 100% White Luminance:** enter a luminance in cd/m². PGenerator+ adjusts the panel light to reach it before an SDR calibration.

### 1D LUT AutoCal Target

The ΔE the greyscale calibration aims for, and the formula (ΔE ITP or ΔE 2000). If the target cannot be reached, the closest result is kept.

### Measurement Options

Output colour format, patch window size, patch delay, the settle time after a mode change, signal range, bit depth, and the size of the exported 3D LUT (17³ or 33³; the TV upload is always the size the TV uses).

### Post-Reading Quality Limits

With **Enable Quality Checks** on, set an average and a maximum ΔE for each sweep. Greyscale uses the formula chosen for the 1D LUT target. ColorChecker and saturation use ΔE 2000.

- **Audit only** flags a job that misses its limits and carries on.
- **Enforce before Apply to All Inputs** measures first, and only copies the settings to the other inputs if every selected sweep passes.

## Running a queue

- **Check Readiness** validates every job without calibrating: it checks each job against the TV in its signal and mode, then restores what it changed.
- **Run queue** starts the batch. It rechecks each job first, so a separate readiness check is not required.

A job that needs more HDMI bandwidth than the current resolution allows, such as 10-bit 4:4:4 at 4K60, is refused before anything starts. Set **Resolution** to 1920x1080 at 60 Hz in [Output settings](Output-Settings), or use YCbCr 4:2:2 or 8-bit for that job.

**When the batch finishes** chooses between restoring the original signal and picture mode, and leaving the last calibrated mode selected. Temporary protection settings are restored either way.

While a batch runs, its progress, **Live charts** and **Activity log** stay at the top of every Automation tab. The live charts show RGB balance and ΔE for greyscale stages, and the colour ΔE for ColorChecker and saturation readings. The **Live Run** tab shows the current job in more detail.

The buttons next to the progress work from any tab:

- **Pause After Stage** pauses at the end of the current stage, and **Resume** continues.
- **Stop** ends the batch after asking you to confirm. The current job ends unfinished and the batch cannot be resumed, but finished jobs keep their results. To carry on later, use Pause After Stage.
- **Edit pending jobs** changes jobs that have not started.

The Calibration workspace is read-only during a batch.

## History

The **History** tab lists finished runs. Each job keeps its own before and after readings, reports and uploaded calibration files. Uploads also appear under [Calibration History](LG-TV-Control#calibration-history) in the LG Display workspace.
