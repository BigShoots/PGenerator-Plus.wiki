# System and updates

![System workspace](images/workspace-system.png)

## Device Info

CPU and memory use, the hostname, the current HDMI resolution, uptime, temperature, memory, and the IP address of each network connection.

## GPU Memory

The renderer needs graphics memory (the CMA pool) for its frame buffers. A single 4K 10-bit frame needs about 32 MB, so for 4K 10-bit patterns choose 256 MB or more. Pick a size and click **Apply & Reboot**; the Pi restarts to apply it.

## Software Update

PGenerator+ updates itself from the [GitHub releases](https://github.com/BigShoots/PGenerator-Plus/releases).

1. Click **Check for Updates**. If a newer version exists, its version, date and release notes appear, and the **Update Available** button shows in the top bar.
2. Click **Install Update**. The Pi downloads the update, installs it and restarts PGenerator+. Leave the page open; it reconnects by itself.

Updates are cumulative, so you can skip versions. Your settings, measurements and calibration files are kept.

You can also update from SSH:

```bash
pgenerator-update check
pgenerator-update apply
```

**Update Source Repo** sets where updates come from. Leave it empty or set it to `BigShoots/PGenerator-Plus`. Some 2.15.1 installations point at an older fork; set this field and click **Save Repo** if Check for Updates finds nothing newer than 2.15.1.

> The Pi has no clock battery. If it could not set its time from the internet, its clock can be far behind, and that used to make update checks fail. Since 2.16.2 the updater corrects the clock from GitHub itself. If a check still fails, the message says why, for example a DNS or certificate problem.

### When an update is not enough

Some changes need a new image, for example moving a Pi 4 from the older BiasiLinux image to the Bookworm image. The release notes say when you need to flash. Back up first (below), flash the new image as described in [Installation](Installation), then restore.

## Backups

- **Export System Settings** downloads a backup: PGenerator+ settings, custom series, custom meter and ICC profiles, calibration history, LUTs, Dolby Vision configurations, reports, and your own diagnostic images and videos. Built-in media, caches, logs, hardware identity and Patch Companion pairings are left out.
- **Import System Settings** restores such a backup.
- **Backup to USB** writes the same backup to a blank USB drive, or refreshes one it wrote before. A drive with other files on it is left alone. Leave the drive plugged in when you re-flash: a freshly flashed Pi restores the backup automatically on its first boot.

## Logs

**Submit Logs** downloads a diagnostic log bundle. Attach it when you [report a problem](https://github.com/BigShoots/PGenerator-Plus/issues).
