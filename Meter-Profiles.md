# Meter profiles

A colorimeter such as an i1Display Pro reads each display technology slightly differently. A **meter profile** corrects for this. PGenerator+ uses two kinds:

| | CCSS | CCMX |
| --- | --- | --- |
| What it holds | The spectrum of the display's red, green, blue and white | A 3×3 matrix that corrects one colorimeter to agree with a reference meter |
| Works with | Any compatible colorimeter on that display technology | The colorimeter it was made for, on that display |
| Made with | A reference spectrophotometer | A reference meter and the colorimeter, measured together |

Choose the profile under **Calibration → Meter Profile (CCSS / CCMX)**. Pick the one for your display model if there is one, otherwise a generic one for its technology. **Auto** uses the built-in profile for the selected display type, and **No Correction** uses the meter's native response, which is right for a spectrophotometer. A SpyderX can use CCMX profiles but not CCSS profiles.

## Bundled profiles

PGenerator+ includes more than 200 profiles: generic technology profiles plus profiles for specific TVs, monitors and projectors (LG, Samsung, Sony, Panasonic, TCL, Hisense, JVC, Epson, EIZO, ASUS, Dell, BenQ, Apple and others). Most are converted from a public collection of i1Display3 spectral measurements, and new releases add the profiles published since the previous one.

## The Meter Profiler workspace

![Meter Profiler](images/workspace-meter-profile.png)

### Importing a profile

Under **Import CCSS, CCMX, EDR, TI3, or spectral CSV**, choose a file, give it a name and click **Upload**. EDR, TI3 and spectral CSV files are converted to CCSS. Your profiles are listed under **Custom profiles** and appear in the Meter Profile list in the Calibration workspace.

### Viewing and exporting

Choose any bundled or custom profile under **Profile Viewer**. A CCSS shows its spectral curves, with the peak wavelength of each colour; a CCMX shows its matrix. **Lock X axis** keeps every CCSS on the same 380 to 780 nm scale so profiles are easy to compare.

To see two CCSS profiles on one chart, open the first and click **Compare**, then choose the second under **Compare with**.

**Export** saves the selected profile as CCSS, CCMX, CSV or EDR. **Delete Profile** removes one of your own profiles. Bundled profiles cannot be deleted.

## Creating a profile

Click **Create Profile**. You need the display connected to the Pi, and the meters plugged into the Pi.

![Create Meter Profile](images/meter-profile-create.png)

### Creating a CCSS

Use this when you have a spectrophotometer and want a correction that any compatible colorimeter can use on this display.

1. **Profile Type:** CCSS - spectral display correction.
2. **Display Technology:** the technology of the display being measured.
3. **Reference Spectrophotometer:** connect it and select it. **High-resolution spectrum** turns on finer spectral sampling (about 3.3 nm) on spectrophotometers that support it.
4. **Profile Name:** for example the display model.
5. Click **Start Creation** and follow the prompts: calibrate the spectrophotometer, aim it at the display, and let it measure the patch set.

The new profile appears under Custom profiles. You can also use it to work out an [alternative white point](Calibration-Settings#alternative-white-point) for the display.

### Creating a CCMX

Use this to make one colorimeter agree with a reference meter on one display. Set **Profile Type** to CCMX, then choose a **CCMX Creation Method**:

- **Measure with a reference meter:** PGenerator+ measures the same patches with the reference meter and with the colorimeter being corrected. Select the **Reference Meter** (a spectrophotometer or another colorimeter) and the **Target Colorimeter**, keep both connected, and follow each prompt. The colorimeter is measured without any other correction, so the new matrix is not stacked on an existing profile.
- **Import an XYZ correction matrix JSON:** makes a CCMX from a matrix file exported by the former PGenerator+ XYZ Correction Matrix tool.
- **Enter a 3x3 correction matrix:** makes a CCMX from a matrix you type in. The corrected XYZ is the matrix times the measured XYZ.

In each case choose the display technology and the target colorimeter, name the profile and click **Start Creation**.

## Backups

Custom profiles are included in **System → Export System Settings**, and are kept when you update PGenerator+.
