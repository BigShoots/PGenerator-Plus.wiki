# System and updates

![System workspace](images/workspace-system.png)

## Device Info

CPU and memory use, the hostname, the current HDMI resolution, uptime, temperature, memory, and the current IP address of each network connection. Ethernet is always listed: **Not connected** means there is no cable, and **No IP address** means the network has not given the Pi one.

## GPU Memory

The renderer needs graphics memory (the CMA pool) for its frame buffers. A single 4K 10-bit frame needs about 32 MB, so for 4K 10-bit patterns choose 256 MB or more. Pick a size and click **Apply & Reboot**; the Pi restarts to apply it.

## Fan

Sets when a cooling fan runs: **Off**, or the CPU temperature at which it starts, from 40 to 80 °C. The card also shows the CPU temperature and what the fan is doing.

- **Pi 5:** for a fan on the board's fan header. The fan speeds up in steps as the Pi gets hotter, and stops about 5 °C below the start temperature.
- **Pi 4:** for a fan with its control wire on GPIO 14, such as the Raspberry Pi 4 Case Fan. It stops again 10 °C below the start temperature. A fan wired only to 5 V and ground always runs.

Click **Apply**. The change usually takes effect at once; if it cannot, the page offers to reboot. With the fan off, the Pi runs hotter and slows itself down above 80 °C. If the Pi's boot configuration sets the fan up with another overlay (PWM, I2C or PoE), the card says so and leaves it alone.

## Software Update

PGenerator+ updates itself from the [GitHub releases](https://github.com/BigShoots/PGenerator-Plus/releases).

1. Click **Check for Updates**. If a newer version exists, its version and date appear, and the **Update Available** button shows in the top bar. Hover or click the **?** beside the latest version to read the release notes.
2. Click **Install Update**. The Pi downloads the update, installs it and restarts PGenerator+. Leave the page open; it reconnects by itself.

Updates are cumulative, so you can skip versions. Your settings, hotspot name and password, measurements and calibration files are kept.

You can also update from SSH:

```bash
pgenerator-update check
pgenerator-update apply
```

**Update Source Repo** sets where updates come from. Leave it empty or set it to `BigShoots/PGenerator-Plus`. Some 2.15.1 installations point at an older fork; set this field and click **Save** if Check for Updates finds nothing newer than 2.15.1.

> The Pi has no clock battery. If it could not set its time from the internet, its clock can be far behind, and that used to make update checks fail. Since 2.16.2 the updater corrects the clock from GitHub itself. If a check still fails, the message says why, for example a DNS or certificate problem.

### When an update is not enough

Some changes need a new image, for example moving a Pi 4 from the older BiasiLinux image to the Bookworm image. The release notes say when you need to flash. Back up first (see [Backup & Logs](#backup--logs)), flash the new image as described in [Installation](Installation), then restore.

## Backup & Logs

These buttons are on the **Backup & Logs** card at the bottom of the workspace.

- **Export System Settings** downloads a backup: PGenerator+ settings, custom series, custom meter and ICC profiles, saved sessions, calibration history, LUTs, Dolby Vision configurations, reports, and your own diagnostic images and videos. Built-in media, caches, logs, hardware identity and Patch Companion pairings are left out.
- **Import System Settings** restores such a backup.
- **Backup to USB** writes the same backup to a blank USB drive, or refreshes one it wrote before. A drive with other files on it is left alone. Leave the drive plugged in when you re-flash: a freshly flashed Pi restores the backup automatically on its first boot.

- **Submit Logs** downloads a diagnostic log bundle with the output and meter settings, the HDMI state, the LG TV and calibration logs, and the records of the last three Automation runs. A later calibration replaces some of these logs, so download it before you start another run. Attach it when you [report a problem](https://github.com/BigShoots/PGenerator-Plus/issues).
