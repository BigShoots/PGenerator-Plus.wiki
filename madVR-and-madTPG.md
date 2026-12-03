# madVR and madTPG

[madVR](https://madvr.com/) is a video renderer for Windows home theatre PCs. It can correct a display with a 3D LUT, and it includes **madTPG**, a test pattern generator that shows patches through madVR's own processing.

PGenerator+ can use madTPG as its patch generator. The meter stays on the Pi, PGenerator+ tells madTPG which patch to show, and the measurement goes through madVR's real output: its levels, dithering, HDR handling and, if you want, its 3D LUT. With this you can:

- measure a display as the madVR PC drives it,
- build a 3D LUT for madVR and load it into madVR from the web interface,
- check that the 3D LUT in madVR does what it should.

madTPG shows SDR and HDR10 patches. HLG and Dolby Vision are not available through it.

## Setting up

On the madVR PC:

1. Make sure madVR is installed.
2. Run **madTPG** (`madTPG.exe` in the madVR folder).
3. In the madVR tray menu, turn on **LAN Access**.
4. Move the madTPG window to the display you want to measure.

In PGenerator+:

1. Open **Calibration** and set **Patch Generator** to **madTPG (madVR)**.
2. Click the gear button next to it to open the **madTPG (madVR) Settings**.
3. Enter the **madVR PC address** (its IP address or name) and click **Connect**.

The status line shows the madVR version and whether the PC outputs TV levels (16-235) or PC levels (0-255). madTPG converts the patches to the right levels itself.

**Fullscreen** and **Window** switch the madTPG window on the PC from here. Patches are drawn in madTPG's own window, so make it full screen on the display being measured. **Patch Size** in Calibration sets the size of the patch and its background, as it does for the Pi's output.

For HDR10 patches, PGenerator+ switches madTPG to HDR and sends it the HDR metadata from [Output settings](Output-Settings#hdr10-and-hlg-metadata).

## Measuring through madVR

With madTPG connected, every read and series in Calibration is shown by madTPG. The **Correction LUT** list decides what happens to madVR's 3D LUT:

| Correction LUT | What is measured |
| --- | --- |
| **None** | The display with madVR's 3D LUT bypassed. Use this to see the uncorrected display. |
| **madVR's active 3D LUT** | The display through the 3D LUT that is loaded in madVR. Use this to check the LUT. |
| A LUT from the library | The display with that LUT applied by PGenerator+, and madVR's own LUT bypassed. Use this to try a LUT before loading it into madVR. |

To check a madVR 3D LUT, read a greyscale and a colour series with **None**, then again with **madVR's active 3D LUT**, and compare. See [Measuring with a meter](Measuring-with-a-Meter).

## Building a 3D LUT for madVR

1. Connect madTPG as above, with the madTPG window full screen on the display.
2. Set the display type, meter profile and **Targets** in Calibration. See [Calibration settings](Calibration-Settings) and [Recommended settings](Recommended-Settings).
3. In the **3D LUT** workspace, click **Select series…**, choose a profiling method and measure it. The profiling patches are always measured with madVR's 3D LUT bypassed.
4. Click **Build 3D LUT**.

See [3D LUT](3D-LUT) for the profiling methods.

## Sending a 3D LUT to madVR

While madTPG is the patch generator, each LUT in the **Solved LUTs** list has a **Send to madVR** button.

1. Click **Send to madVR** on the LUT.
2. Choose the **madVR 3D LUT slot** for the LUT's colour space: BT.709, SMPTE-C, EBU/PAL, BT.2020 or DCI-P3. The slot that matches the LUT is preselected.
3. Tick **Keep it in madVR's settings** to make it permanent. Otherwise madVR uses it only for this madTPG session.
4. Click **Send to madVR**.

A `.cube` is converted to madVR's own `.3dlut` format first (about 96 MB; it takes a few seconds) and added to the LUT library. An HDR (PQ) LUT is loaded as madVR's HDR 3D LUT for that slot.

You can also download any LUT as `.3dlut` from the Solved LUTs list and load it in madVR's settings by hand, under **devices → your display → calibration**.

3D LUTs made by LG Auto Cal for HDR are built for the TV's own calibration data, not for a PQ signal, and cannot be sent to madVR.

## Importing a madVR LUT

**Import madVR .3dlut** in the 3D LUT workspace adds an existing madVR LUT to the library. You can then view it as a cube, or select it as the **Correction LUT** to measure what it does, with madTPG, the Patch Companion or the Pi's own output.

## Problems

| Problem | Try |
| --- | --- |
| **Not connected to madTPG** | Check madTPG is running, **LAN Access** is on in the madVR tray menu, and the PC's firewall allows madTPG on your network. |
| "madTPG could not show the patch" | Check madVR is installed and the madTPG window is open. |
| "madTPG shows SDR and HDR10 patches only" | Set the signal mode to SDR or HDR10. |
| HDR patches look like SDR | Check that Windows and the display support HDR on that output; madTPG switches to HDR itself when PGenerator+ asks. |
