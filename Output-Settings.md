# Output settings

The **Output** workspace sets what the Pi sends over HDMI. After you change a setting, a **Settings changed** bar appears: click **Apply & Restart** to send the new signal. The display goes black for a moment while it changes.

![Output settings](images/workspace-output.png)

Not sure what to choose? See [Recommended settings](Recommended-Settings).

If you use calibration software that controls the signal itself (for example Calman's generator settings), it can change these settings during a session. See [Calibration software](Calibration-Software).

## Display Settings

The card opens with a drawing of the Pi's HDMI ports in the order they sit on the board. The port with a display on it is filled green, with the active mode beside it. PGenerator+ drives **HDMI 0**. If the display is on the other port, that port is filled orange and the text tells you to move the cable to HDMI 0 for full output control.

| Setting | Choices | Notes |
| --- | --- | --- |
| **Resolution** | The modes your display reports | Read from the display's EDID. The default is 1080p at 60 Hz. Choose 4K yourself if you want it. |
| **Signal Mode** | SDR, HDR10 (PQ), HLG, Dolby Vision | Extra settings appear for HDR10, HLG and Dolby Vision. |
| **Bit Depth** | 8-bit, 10-bit, 12-bit | 10-bit or more is recommended for HDR. Standard Dolby Vision is always 8-bit, so the setting is greyed out. |
| **Color Format** | RGB, YCbCr 4:4:4, YCbCr 4:2:2 | |
| **Colorimetry** | BT.709, BT.2020 | Signalled to the display in the AVI infoframe. Standard Dolby Vision has its own choices, [below](#dolby-vision). |
| **Range** | Default, Limited, Full | The labels show the code values for the chosen bit depth, for example Limited (64-940) at 10-bit. YCbCr is always sent at limited range. |

**Defaults** next to the title resets the output to SDR, 8-bit RGB, Full range, BT.709 at 1080p 60 Hz, and the HDR metadata to 1000 / 0.005 nits.

## HDR10 and HLG metadata

When the signal mode is HDR10 or HLG, you can set the metadata sent in the HDR (DRM) infoframe:

- **EOTF:** SDR Gamma, HDR Gamma, ST.2084 (PQ) or HLG.
- **Primaries:** BT.709, BT.2020 / D65, P3-D65 or DCI-P3 (theatrical).
- **Max Luma and Min Luma:** the mastering display's peak and black level, in nits.
- **MaxCLL and MaxFALL:** content light levels.

Many TVs use these values to choose their tone mapping, so measurements change when you change them. Use the values your calibration target asks for.

## Dolby Vision

- **Transport:**
  - **Standard** (recommended) lets the display do the Dolby Vision processing. This is the mode to use for calibration.
  - **Low Latency (LLDV)** has the source do the processing. Some displays that strictly require true LLDV show a green or magenta picture in this mode; if that happens, use Standard.
- **Colorimetry:** with the Standard transport, **Default** or **BT.2020**. Default is the right choice for most displays. On an LG C1 the BT.2020 flag changed how the TV decoded saturated colours: red measured about 8% dimmer and blue about 8% brighter. Low Latency always sends BT.2020.
- **Map Mode:** **Relative (Calibration)** for calibrating, **Absolute (Mastering)** for checking against mastering levels.
- **Max Luma, Min Luma, MaxCLL, MaxFALL:** **Use display peak & black** fills them in from the Dolby Vision block of the display's EDID.

## Idle Screen

When nothing is using the display, the Pi shows a dim screensaver. It lists the signal you asked for next to the signal actually being sent, the addresses where the Pi can be reached, and the target colour space and white point chosen in Calibration. It moves every 20 seconds to protect the panel.

![The idle screen](images/idle-screen-preview.png)

- **Signal Output Screensaver:** turns the idle screen on or off.
- **Idle Time:** how long the display must be unused before it appears (30 seconds to 30 minutes).
- **Show now / Hide:** put it on the TV now, or take it off. It comes back after the idle time.
- **Preview:** shows the idle screen in your browser.

A value in the **Sent** column that differs from **Requested** means the display or the driver did not accept a setting. The Sent column is read back from the HDMI driver.

## Checking what is sent

To see the exact HDMI infoframes, open the **Live Information** panel from the tab on the right edge. See [Web interface tour](Web-UI-Tour#the-live-information-panel).
