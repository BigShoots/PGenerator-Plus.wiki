# Calibration software

PGenerator+ can be the pattern source for calibration software running on your computer. The software tells the Pi which patch to show; your meter stays connected to the computer.

| Software | Protocol | Port | Who connects |
| --- | --- | --- | --- |
| Calman | Unified Pattern Generator Control Interface (UPGCI) | 2100 | Calman connects to the Pi |
| ColourSpace, LightSpace | XML network protocol | 85 | The software connects to the Pi |
| HCFR | Network pattern generator | 85 | HCFR connects to the Pi |
| HCFR, DisplayCAL, Calman (Resolve) | Resolve XML protocol | 20002 | The Pi connects to the software |

The status bar at the top of the web interface shows the name of the software that is connected (**Cal:**). The idle screen never replaces a pattern your software is showing; it only appears once the display has been cleared and left unused for the idle time.

## Finding the Pi

Most software can find the Pi automatically: it answers discovery requests on UDP port 1977 with its name, **PGenerator+**. If discovery does not work on your network, type in the Pi's IP address. The idle screen on the TV shows it.

## Calman

1. In your workflow, click **Find Source**.
2. Choose manufacturer **SpectraCal** (or **Portrait Displays**), model **SpectraCal - Unified Pattern Generator Control Interface**.
3. Enter the Pi's IP address and click **Connect**.

Calman can switch the Pi between SDR, HDR10, HLG and Dolby Vision and set the HDMI format and HDR metadata from its generator settings, so you do not need to change them in the web interface. HDR patterns are sent at 10-bit.

> Portrait Displays removed UPGCI from Calman **Home** licences from version 5.15 (the 2024 releases). With a Home licence you need Calman 5.14 or older, a higher licence tier, or other software such as ColourSpace or HCFR. PGenerator+ is an independent project and is not affiliated with or endorsed by Portrait Displays.

## ColourSpace and LightSpace

1. Open **Hardware Options**.
2. Choose hardware **Network** (or **PGenerator** if it is listed).
3. Enter the Pi's IP address in **Network Address** and click **Connect**.

## HCFR

1. Go to **Measures → Generator → Configure**.
2. Choose **Network** and enter the Pi's IP address.

## Resolve protocol (HCFR, DisplayCAL, Calman)

With Resolve, the Pi connects out to the calibration software. This is useful when the software cannot reach the Pi directly, for example when they are on different networks.

1. Start the Resolve pattern source in your software (it listens on port 20002).
2. In PGenerator+, go to **Connectivity → Resolve Protocol**.
3. Enter the computer's IP address and port, then click **Connect**.

**Patch Size Override** forces a patch size if the software's own size is not what you want, and **Force centered patch** keeps the patch in the middle of the screen.

Some Calman workflows expect a Resolve connection on the same computer. Windows can forward the local port to the Pi. In a Command Prompt opened as administrator, with your Pi's address in place of `PI_ADDRESS`:

```
netsh interface portproxy add v4tov4 listenport=20002 listenaddress=0.0.0.0 connectport=20002 connectaddress=PI_ADDRESS
```

To undo it:

```
netsh interface portproxy delete v4tov4 listenport=20002 listenaddress=0.0.0.0
```

## Dolby Vision

Software that already works with PGenerator 1.6 for Dolby Vision works the same way with PGenerator+: it sends ordinary 8-bit patterns on port 85, and the Pi converts them for the Dolby Vision signal.
