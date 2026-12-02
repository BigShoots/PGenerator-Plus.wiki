# Diagnostic patterns

The **Patterns** workspace has test images and videos for setting a display's basic picture controls by eye, before you measure or calibrate.

![Diagnostic patterns](images/workspace-patterns.png)

Click a pattern to put it on the display. Click it again, or press **Stop**, to clear it. The **Showing** line tells you what is on the display.

| Group | Pattern | Use it to set |
| --- | --- | --- |
| **Brightness** | Black Clipping (image and AVS video) | Black level: raise brightness until the bars just above black are visible, while black stays black. |
| **Contrast** | White Clipping (image and AVS video), APL Clipping | White level: lower contrast until the bars just below white are visible. |
| **Color** | Color Bars, Flashing Color Bars | Color and tint. |
| **Gradation** | Gray Ramp | Banding and a neutral grey across the range. |
| **Picture size** | Overscan, Sharpness & Overscan | Turn off overscan (Just Scan, Screen Fit or similar) and set sharpness. |

Patterns marked **AVS video** are short videos from the AVS HD 709 test disc and play in SDR.

## Your own patterns

Under **Your patterns**, click **Add image or video** to upload your own PNG, JPEG, GIF, MP4 or MOV files. They appear next to the built-in patterns and are included in **Export System Settings** backups.

## Patterns for calibration

The patches used for measuring (windows, greyscale steps, colours) are not on this page. They are shown automatically by a measurement series on the Pi, or by your calibration software. See [Measuring with a meter](Measuring-with-a-Meter) and [Calibration software](Calibration-Software).
