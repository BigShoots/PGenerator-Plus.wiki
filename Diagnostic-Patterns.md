# Diagnostic patterns

The **Patterns** workspace has test images and videos for setting a display's basic picture controls by eye, before you measure or calibrate.

![Diagnostic patterns](images/workspace-patterns.png)

Each tile shows a small preview of its pattern. Click a pattern to put it on the display. Click it again, or press **Stop**, to clear it. The **Showing** line tells you what is on the display. The Showing line and its Stop button also appear at the top of the other workspaces while a pattern is up, so you can stop it from anywhere.

| Group | Pattern | Use it to set |
| --- | --- | --- |
| **Brightness** | Black Clipping (image and AVS video) | Black level: raise brightness until the bars just above black are visible, while black stays black. |
| **Contrast** | White Clipping (image and AVS video), APL Clipping | White level: lower contrast until the bars just below white are visible. |
| **Color** | Color Bars, Flashing Color Bars | Color and tint. |
| **Gradation** | Gray Ramp | Banding and a neutral grey across the range. The ramp is dithered, so any banding you see comes from the display or its processing. |
| **Picture size** | Overscan, Sharpness & Overscan | Turn off overscan (Just Scan, Screen Fit or similar) and set sharpness. |

Patterns marked **AVS video** are short videos from the AVS HD 709 test disc and play in SDR.

In SDR, the clipping images follow the output range: black sits at code 16 and white at 235 on a limited-range signal, and at 0 and 255 on RGB Full.

## Clipping patterns in HDR10

The two clipping images change when the signal mode is HDR10:

- **Black Clipping** shows thirteen steps just above black, from about 0.0006 to 0.4 nits. Each bar is labelled with the 10-bit code it has on the HDMI link: about 68 to 160 on YCbCr or limited-range RGB, where 64 is black, and 5 to 112 on full-range RGB, where 0 is black. Every bar should be visible, the lowest only just, with the background still black.
- **White Clipping** is a peak-white (10,000 nit) screen with rows of bars, each at the level printed under it: 50-nit steps from 100 to 1500 nits, then wider steps to 9000. The highest-numbered bar you can still see is where the display stops resolving highlights. The white field is large, so an OLED dims the whole picture; the bars keep their order.

## Your own patterns

Under **Your patterns**, click **Add images or videos** to upload your own PNG, JPEG, GIF, MP4 or MOV files. You can choose several at once. A popup lists each file with its own progress. For a video, set **Limited** or **Full** range beside its name, then click **Upload**. A file that fails does not stop the others, and its row says why.

Your patterns appear next to the built-in ones, each with a thumbnail, and are included in **Export System Settings** backups. **Download all** saves every image and video you added as one zip file.

## Patterns for calibration

The patches used for measuring (windows, greyscale steps, colours) are not on this page. They are shown automatically by a measurement series on the Pi, or by your calibration software. See [Measuring with a meter](Measuring-with-a-Meter) and [Calibration software](Calibration-Software).
