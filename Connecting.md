# Connecting to PGenerator+

The web interface is served by the Pi on port 80. Pick whichever connection suits your setup; several can be active at once. The idle screen on the TV lists every address the Pi currently has.

| Connection | Address of the web interface |
| --- | --- |
| Ethernet to your router | `http://pgenerator.local`, `http://PGenerator-Plus.local`, or the IP shown on the idle screen |
| Ethernet cable straight to your computer | `http://10.10.13.1` (or `http://169.254.13.1`) |
| The Pi's own Wi-Fi network | `http://10.10.10.1` |
| Bluetooth | `http://10.10.11.1` |
| Your Wi-Fi network | `http://pgenerator.local` or the IP shown on the idle screen |

## Ethernet to your router

Plug the Pi into your router or switch. It gets an address from your network. Open `http://pgenerator.local` in a browser. If your computer does not resolve `.local` names, use the IP address from the idle screen or from your router.

## Ethernet straight to your computer

You can connect a computer to the Pi with a single Ethernet cable, with no router.

1. Connect the cable and wait a few seconds.
2. Your computer gets a `10.10.13.x` address from the Pi.
3. Open `http://10.10.13.1`.

If Windows has already given up and assigned itself a `169.254.x.x` address, the Pi also answers at `http://169.254.13.1` right away. The Pi does not hand out a gateway, so your computer keeps its normal internet connection over Wi-Fi. The direct connection switches itself off as soon as the Pi is plugged into a normal network.

## The Pi's own Wi-Fi network

The Pi runs its own Wi-Fi access point.

- **Network name:** `PGenerator`
- **Password:** `PGenerator`

Join it, then open `http://10.10.10.1`. You can change the network name and password under **Connectivity → WiFi Access Point**. PGenerator+ confirms the change and shows how to reconnect before the Wi-Fi restarts.

![Joining the PGenerator Wi-Fi network](images/join-wifi-pan.png)

## Bluetooth

The Pi offers a Bluetooth network (PAN). It appears as **PGenerator+** in Bluetooth lists (older versions used PGenerator).

1. On your computer, add a Bluetooth device and choose PGenerator+.

   ![Add a Bluetooth device](images/add-bluetooth-device.png) ![Choose Bluetooth](images/select-bluetooth.png) ![Choose the Pi](images/select-pgenerator.png)

2. In Windows, open the device in **Bluetooth & devices**, then click **Join** next to **Personal Area Network (PAN)**.

   ![Join the Bluetooth network](images/join-bt-pan.png)

3. Open `http://10.10.11.1`.

If your computer paired with the Pi before version 2.16.2, remove it from the computer's Bluetooth devices and pair again so the new name shows.

## Your Wi-Fi network

Connect to the Pi another way first, then go to **Connectivity → WiFi Client**, click **Scan Networks**, pick your network and enter its password. After that, the Pi joins your Wi-Fi on every boot.

![The Connectivity workspace](images/workspace-connectivity.png)

## Calibration software

Calibration software on your computer finds the Pi automatically on most networks, or you can type in its IP address. See [Calibration software](Calibration-Software).
