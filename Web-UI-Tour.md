# Web interface tour

The web interface has two layouts. **Desktop** puts each area in its own workspace with a sidebar. **Tablet** stacks everything as cards on one scrolling page, which suits phones and tablets. Switch with the **Tablet / Desktop** buttons at the top, or under **UI Settings**.

![Desktop layout](images/workspace-output.png)

## The top bar

From left to right:

- The **version** that is installed.
- **Tablet / Desktop** layout switch.
- **Power** button: shuts the Pi down. It stays off until you unplug and reconnect its power.
- **Reboot** button (circular arrow): restarts the Pi.
- Status: response time to the Pi, Pi temperature, the calibration software connected right now (**Cal: none** when nothing is connected), and the USB meter that is plugged in.

When a new version is available, an **Update Available** button appears here too.

## Workspaces

| Workspace | What it is for |
| --- | --- |
| **Output** | Resolution, signal mode (SDR, HDR10, HLG, Dolby Vision), HDMI format and the idle screen. See [Output settings](Output-Settings). |
| **Patterns** | Test images and videos for setting a TV's basic controls by eye. See [Diagnostic patterns](Diagnostic-Patterns). |
| **Calibration** | Meter settings, targets, measurement series, charts and LG Auto Cal. See [Measuring with a meter](Measuring-with-a-Meter) and [Calibration settings](Calibration-Settings). |
| **3D LUT** | Build a 3D LUT from measurements, view it as a cube and export it. See [3D LUT](3D-LUT). |
| **Display Profiler** | Build an ICC profile for a computer monitor. See [Display Profiler](Display-Profiler). |
| **Meter Profiler** | Import, view and export meter corrections (CCSS and CCMX). See [Meter profiles](Meter-Profiles). |
| **LG Display** | Pair and control an LG TV, and see the calibrations uploaded to it. See [LG TV control](LG-TV-Control). |
| **Automation** | Calibrate several picture modes and signal formats in one unattended run. Appears once an LG TV is connected. See [Automation](Automation). |
| **Connectivity** | Wi-Fi, the Pi's own access point, Bluetooth and the Resolve protocol. See [Connecting](Connecting). |
| **UI Settings** | Layout, light or dark theme, chart focus and zoom. |
| **Session** | Start, reopen, rename and delete named measurement sessions, and export or import one as an HCFR file. See [Sessions](Sessions). |
| **System** | Device information, graphics memory, the fan, software updates, backups and logs. See [System and updates](System-and-Updates). |

## The live information panel

The tab on the right edge opens the **Live Information** panel. It stays open while you move between workspaces and shows:

- the output currently selected (resolution, signal mode, bit depth, format, colorimetry, range) and its HDR metadata;
- the raw AVI and DRM (HDR) **HDMI infoframes** the Pi is sending;
- **HDMI-CEC** controls for the TV (power on, standby, volume, mute) and a scan of the devices on the HDMI bus;
- device information such as CPU and memory use, temperature and the current address of each network connection.

![The live information panel](images/side-drawer.png)

## Tablet layout

![Tablet layout](images/layout-tablet.png)

In the tablet layout, cards can be collapsed with the arrow at their top right, and rearranged by dragging the handle (☰) next to their title. The order is remembered by your browser.

## UI Settings

![UI Settings](images/workspace-ui-settings.png)

- **Interface Layout:** Tablet or Desktop.
- **Theme:** Dark or Light.
- **Chart Focus:** highlights the selected patch on the greyscale charts. Its values stay in full colour with a dot on each line, and the other values dim slightly. It follows a patch you select by hand (a thumbnail or a click on a chart) and is off while a series or an Auto Cal is running.
- **Desktop Zoom:** scales the whole desktop layout, like browser zoom. It does not affect the tablet layout.

These settings are stored in your browser, so each computer or phone keeps its own.
