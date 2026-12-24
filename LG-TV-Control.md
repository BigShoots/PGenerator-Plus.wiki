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
- **Remove Calibration** (SDR picture modes only) deletes the 1D and 3D LUTs stored in the active picture mode and returns it to the TV's factory colour data. Brightness, contrast and the other menu settings stay as they are. It cannot be undone, but you can upload a saved calibration again from [Calibration History](#calibration-history). The picture reset in the TV's own menu keeps the stored LUTs.
- **Apply to All Inputs** copies the active picture mode's settings to the same mode on every other input, like **Picture → Apply to All Inputs** on the TV. What those inputs held for that mode is overwritten and cannot be recovered, so use it after calibrating, when you are happy with the mode.

The **HDMI-CEC** controls in the [Live Information panel](Web-UI-Tour#the-live-information-panel) can power the TV on, put it in standby and change the volume, with or without a network connection.

## Calibration History

Every 1D LUT, 3D LUT and Dolby Vision configuration that Auto Cal uploads is kept under **Calibration History**, with the TV model, picture mode and signal it was made for.

- **Download** saves the file.
- **Reupload** sends it to the TV again. Switch the Pi to the signal the item was made for first (SDR, HDR10 or Dolby Vision). Reupload restores only that item. The rest of the picture mode stays as it is.
- **Fine tune** (3D LUTs) makes a saved LUT more accurate. See below.

### Fine tuning a 3D LUT

Fine tune loads a saved 3D LUT on the TV, measures colours through it, corrects what is still off and measures again. It works on any saved SDR or HDR10 LUT. Auto Cal already does this as its last step when you choose [Matrix + Fine tune](LG-Auto-Cal#matrix--fine-tune).

1. Switch the Pi to the signal the LUT was made for, and the TV to the same picture mode. The picture mode has to hold the greyscale (1D LUT) the 3D LUT was made with. If you have calibrated that mode again since, reupload the matching 1D LUT first.
2. Put the meter on the screen.
3. Click **Fine tune** on the LUT and confirm. A window shows each step and the average and highest ΔE 2000 of every round. It usually takes 5 to 20 minutes in SDR and 15 to 25 minutes in HDR10.

A correction is kept only if the average error goes down and the highest does not go up. The new LUT is added to Calibration History. The original stays there too. **Stop** ends early and leaves the best LUT measured so far on the TV.

Greys are not changed. If white and the palest colours are what is left, calibrate greyscale again.

How much it helps depends on the signal and the panel:

- **SDR:** on an LG C1, the average ColorChecker error went from 1.9 to 0.6 ΔE 2000.
- **HDR10:** on an LG C2, a matrix LUT went from 0.74 to 0.42 ΔE 2000 on the ColorChecker, and the highest error from 4.3 to 1.0. Saturated colours gain the most, because a matrix leaves them too dim.
