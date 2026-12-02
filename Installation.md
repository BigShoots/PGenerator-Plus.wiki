# Installation

One image works in both the Raspberry Pi 4 and the Raspberry Pi 5. It is based on Raspberry Pi OS Bookworm.

## 1. Download

From the [latest release](https://github.com/BigShoots/PGenerator-Plus/releases/latest), download:

- `PGenerator_Plus_vX.Y.Z_pi4_pi5_bookworm.img.7z`, the image
- `PGenerator_Plus_vX.Y.Z_sha256.txt`, to check the download (optional)

## 2. Extract

The image is compressed with 7-Zip. Extract it to get the `.img` file:

- **Windows:** [7-Zip](https://www.7-zip.org/)
- **macOS:** [Keka](https://www.keka.io/) or [BetterZip](https://macitbetter.com/)
- **Linux:** `7z x PGenerator_Plus_vX.Y.Z_pi4_pi5_bookworm.img.7z`

To check the file, compare its SHA256 with the line for the `.img` (or the `.7z`) in the `_sha256.txt` file.

## 3. Write the image

Write the `.img` to a microSD card or USB drive of 8 GB or more with [Raspberry Pi Imager](https://www.raspberrypi.com/software/) ("Use custom"), [balenaEtcher](https://etcher.balena.io/) or [Rufus](https://rufus.ie/). Everything on the card is erased.

## 4. First boot

1. Connect the Pi to the display with HDMI, using the HDMI port next to the power socket (HDMI 0).
2. Insert the card or USB drive and power the Pi on.
3. The PGenerator+ splash screen appears on the display while the Pi starts. The first boot takes a little longer than later ones.
4. Once it is up, the display shows the idle screen with the signal being sent and the addresses where the Pi can be reached.

![The idle screen on the TV](images/idle-screen-preview.png)

Now [connect to the web interface](Connecting).

## Updating an existing installation

You do not need to re-flash for most new versions: use **Software Update** in the web interface. See [System and updates](System-and-Updates).

> **Pi 4 on the older BiasiLinux image:** BiasiLinux-based images (2.15.x and older on the Pi 4) cannot be updated to the Bookworm image over the air. Flash the new image instead. Settings and calibration files are not carried over, so use **Export System Settings** on the old image first and **Import System Settings** afterwards.

## Logging in over SSH

The image has SSH enabled. The user is `root`, the password is `PGenerator!!$`. You do not need SSH for normal use. If the Pi is on a network other people use, change the password with `passwd`.
