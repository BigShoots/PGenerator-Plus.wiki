# 3D LUT

The **3D LUT** workspace builds a 3D LUT from measurements, shows it as a cube and exports it for video players, processors and TVs.

![3D LUT workspace](images/workspace-3d-lut.png)

For an LG TV, [LG Auto Cal](LG-Auto-Cal) measures, builds and uploads the 3D LUT for you. Use this workspace for other devices, or to look at and export the LUTs Auto Cal made.

## Building a 3D LUT

1. Set the display type, meter profile, patch size and **Targets** (colour space, gamma, white point) in the **Calibration** workspace. See [Calibration settings](Calibration-Settings). Calibrate greyscale first if the display allows it.
2. Under **Profiling series**, click **Select series…** and choose a profiling method.

   ![Select 3D LUT Series](images/lut-select-series.png)

3. Measure the series. The patches are shown on the Pi's output and read with your meter.
4. Click **Build 3D LUT**. When it is solved, download it or view it in 3D.

**Include greyscale / white in 3D LUT** is ticked by default, so the LUT also brings white and the greys to the [white point](Calibration-Settings#white-point) set in Calibration. Untick it only if a separate 1D greyscale correction is already applied.

### Profiling methods

| Method | Patches | What it measures |
| --- | --- | --- |
| **Matrix** | 5 | White, red, green, blue and black. Fastest; corrects the primaries only. |
| **Skeleton** | 45 | Ramps of white, red, green and blue at several levels. |
| **Hybrid 3³** (recommended) | 63 | The skeleton plus a 3×3×3 cube of colours inside the gamut. The best balance of time and accuracy. |
| **Hybrid 5³** | 161 | The skeleton plus a 5×5×5 cube. |
| **Hybrid 9³** | 765 | The skeleton plus a 9×9×9 cube. |
| **Lattice series** | N³ | A full cube only, from a lattice series you generate. |

### Lattice series

**Custom Series → New 3D LUT Lattice…** generates an N×N×N cube of patches for the current signal mode:

- **Cube size** per axis, and optional **greyscale points**.
- **Skip below luminance %** leaves out patches too dark to measure well.
- **Measurement order:** **Spread** mixes bright and dark patches so the panel does not heat up; **Grid order** measures the cube in sequence.
- **Node spacing:** **Signal-uniform** uses equal code steps. **Light-uniform** spaces the nodes evenly in light, which covers the inside of the gamut better for HDR.

A lattice series can also be exported for CalMAN or ColourSpace.

## Solved LUTs

Every LUT built here or by LG Auto Cal is listed under **Solved LUTs**. Download it as:

- **.cube:** for Resolve, madVR, LUT boxes and most other software.
- **.3dl:** for software that uses the Autodesk/Kodak 3DL format.
- **.3dlut:** for madVR.

The red **×** deletes a LUT.

While madTPG is the patch generator, each LUT also has a **Send to madVR** button that loads it straight into madVR. See [madVR and madTPG](madVR-and-madTPG#sending-a-3d-lut-to-madvr).

## Viewing a LUT

Click a solved LUT to show it in the **3D LUT cube** viewer. Hollow boxes are the input nodes, and filled dots show where the LUT sends them; the line between them shows how far a colour is moved. A LUT that changes nothing has every dot in the middle of its box. Drag to rotate, scroll to zoom, double-click to reset.

- **Targets** shows or hides the input boxes and connecting lines.
- **Full lattice** draws every node instead of 9 per axis. Large LUTs are slow to rotate.
- **Marker size** changes the size of the boxes and dots.

## Importing

- **Import .cube (preview)** loads a `.cube` file to look at. It is not applied to anything.
- **Import madVR .3dlut** adds a madVR LUT to the LUT library.

Imported and solved LUTs can be chosen as the **Correction LUT** in the Calibration workspace, to measure the display with and without the LUT. See [Measuring with a meter](Measuring-with-a-Meter#checking-a-correction).
