# Troubleshooting

If none of this helps, [open an issue](https://github.com/BigShoots/PGenerator-Plus/issues) and attach the bundle from **System → Submit Logs**.

## Connecting

**`pgenerator.local` does not open.**
Use the IP address shown on the idle screen on the TV, or the one your router lists. Some networks and older Windows versions do not resolve `.local` names. `PGenerator-Plus.local` works as well.

**The direct Ethernet connection gets no address.**
Wait about a minute: Windows gives up on DHCP and picks a `169.254.x.x` address, and the Pi answers at `http://169.254.13.1`. See [Connecting](Connecting#ethernet-straight-to-your-computer).

**Bluetooth shows the old name, or will not join.**
Remove the Pi from your computer's Bluetooth devices and pair again. Under **Connectivity → Bluetooth PAN**, **Restart PAN** restarts the Bluetooth network.

## Picture

**The TV shows no picture.**
Check that the HDMI cable is in the port next to the power socket (HDMI 0) and that the TV is on the right input. If the picture went away after PGenerator+ restarted, reboot the Pi (reboot button in the top bar).

**"Pattern renderer failed to start".**
Try again, or reboot the Pi. This can happen right after the output settings change, especially when switching to HDR.

**Dolby Vision shows a green or magenta picture.**
Set **Output → Transport** to **Standard**. See [Output settings](Output-Settings#dolby-vision).

**The TV says HDR or Dolby Vision while the Pi sends SDR.**
Some TVs keep the last mode on an input. Check what the Pi actually sends in the **Sent** column of the idle screen or the HDMI infoframes in the [Live Information panel](Web-UI-Tour#the-live-information-panel). Switching the TV's input away and back usually clears it.

## Meter

**The meter is not detected.**
Unplug it, wait a few seconds and plug it in again, directly into the Pi rather than through a hub. The status bar at the top shows the meter once it is found.

**Readings are unstable on an OLED.**
Turn on **Pattern Insertion**, increase **Pattern Delay**, and use a 10% window. See [Calibration settings](Calibration-Settings#patterns-and-measurement).

## LG TV

**The LG TV is not detected or offered for pairing.**
Turn on **SIMPLINK (HDMI-CEC)** on the TV, make sure the TV and the Pi are on the same network, and click **Scan** in the **LG Display** workspace. You can always type the TV's IP address under **TV IP**.

**The TV shows as disconnected.**
Click **Connect** in the **LG Display** workspace. This is needed after the Pi or PGenerator+ restarts. The saved pairing is reused; no new PIN is needed.

**"Unexpected hello response from TV".**
The TV did not accept the connection, often because it is in standby or still starting. Turn it on, wait a moment and click **Connect**.

## LG Auto Cal

**"Full Auto Cal is set to calibrate X, but the TV is in Y".**
The TV is in a different picture mode from the one chosen in the wizard. Set the TV to the chosen mode, or choose the mode the TV is in, and start again. Nothing has been written to the TV.

**"LG DDC 1D LUT white-balance writes are not mapped for picture mode …".**
That picture mode cannot hold a calibration (for example Vivid or Standard). Choose one of the modes listed in [LG Auto Cal](LG-Auto-Cal#picture-modes-that-can-be-calibrated).

**"LG picture-mode reset failed".**
Check that the TV is on and connected, then click **Retry**. **Continue anyway** skips the reset, so the calibration starts from whatever is in the picture mode; use it only if you know the mode is already clean.

## Updates

**Check for Updates fails.**
Check that the Pi has internet access. Since 2.16.2 the updater sets a wrong clock by itself; the error message says what else went wrong. If no update newer than 2.15.1 is ever found, set **Update Source Repo** to `BigShoots/PGenerator-Plus`. See [System and updates](System-and-Updates#software-update).

**A Pi 4 says "no update payload".**
It is still on the older BiasiLinux image. Flash the current image instead; see [Installation](Installation#updating-an-existing-installation).
