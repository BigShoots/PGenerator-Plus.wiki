# LG TV control

PGenerator+ can connect to an LG webOS TV over your network. Once paired it can switch picture modes, change picture settings, upload calibration data and run [LG Auto Cal](LG-Auto-Cal), all from the web interface.

## Before you start

- The TV and the Pi must be on the same network (Ethernet or Wi-Fi).
- The TV must be switched on. To wake it from standby over HDMI, turn on **SIMPLINK (HDMI-CEC)** in the TV's settings.

## Pairing

![LG Display workspace](images/workspace-display-control.png)

**Automatically:** when the Pi is connected to an LG TV over HDMI with SIMPLINK on, PGenerator+ recognises the TV, finds its address on the network and asks whether to pair with it. Accept, then enter the PIN the TV shows.

**By hand:**

1. Open the **LG Display** workspace.
2. Click **Scan**. TVs found on the network appear under **Found LG TVs**. Click one to use its address, or type the TV's IP address under **TV IP**.
3. Click **Connect**, then enter the PIN shown on the TV.

PGenerator+ saves the pairing key. Later connections reuse it without a new PIN. If the TV shows as disconnected, for example after the Pi or PGenerator+ restarts, click **Connect** again. **Forget Pairing** deletes the saved key for the selected TV. Several TVs can be paired; each keeps its own key.

## Controlling the TV

- **Picture Mode:** switches the TV's picture mode. The list follows the current signal (SDR, HDR10, Dolby Vision).
- **Current Input:** the HDMI input the TV is showing.
- **Calibration Mode:** turns the TV's calibration mode on or off. You normally leave this to Auto Cal.
- **Refresh:** reads the TV's current state again.

### Display Control

**Display Control** opens the TV's picture settings for the current input and picture mode, so you can change them without the remote:

- Brightness, contrast, black level, and panel light (Backlight, OLED Light or OLED Pixel Brightness, depending on the TV), and peak brightness.
- Colour, tint, sharpness, gamma, colour temperature and colour gamut.
- Processing: energy saving, dynamic contrast, HDR dynamic tone mapping, dynamic colour, local dimming, noise reduction, smooth gradation, super resolution, real cinema, eye comfort mode, black frame insertion and TruMotion.

Which controls appear depends on the TV model, firmware, signal and picture mode. A control the TV does not report or allow is shown as unavailable.

- **Refresh Settings** reads the values from the TV again.
- **Verify this TV** reads which settings this TV supports in the current input and picture mode. It changes nothing.
- **Reset Picture Mode** resets the active picture mode to its defaults.
- **Apply to All Inputs** copies the active picture mode's settings to the same mode on every other input, like **Picture → Apply to All Inputs** on the TV. What those inputs held for that mode is overwritten and cannot be recovered, so use it after calibrating, when you are happy with the mode.

The **HDMI-CEC** controls in the [Live Information panel](Web-UI-Tour#the-live-information-panel) can power the TV on, put it in standby and change the volume, with or without a network connection.

## Calibration History

Every 1D LUT, 3D LUT and Dolby Vision configuration that Auto Cal uploads is kept under **Calibration History**, with the TV model, picture mode and signal it was made for.

- **Download** saves the file.
- **Reupload** sends it to the TV again. Switch the Pi to the signal the item was made for first (SDR, HDR10 or Dolby Vision). Reupload restores only that item, not the whole picture mode.
