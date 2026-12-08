# USB devices in WSL (J-Link, nRF boards)

WSL has no direct access to USB. [usbipd-win](https://github.com/dorssel/usbipd-win) shares a USB device
from Windows to WSL over USB/IP. It is in `windows/winget.json` (`dorssel.usbipd-win`).

While a device is attached to WSL, Windows cannot use it (nRF Connect for Desktop, J-Link tools on
Windows). Detach it to give it back.

## Attach a device

In PowerShell on Windows:

```powershell
usbipd list                              # find the BUSID, e.g. 1-4, and the VID:PID
usbipd bind --busid 1-4                  # once per device and port, needs admin
usbipd attach --wsl --busid 1-4          # every time the device is plugged in
```

`bind` is remembered, `attach` is not. To attach again automatically every time the device is plugged in,
keep this running:

```powershell
usbipd attach --wsl --busid 1-4 --auto-attach
```

Devices can also be picked by VID:PID instead of bus id: `--hardware-id 1366:1051` (J-Link on a Nordic DK).

Detach with `usbipd detach --busid 1-4`, or just unplug the device.

## Check in WSL

```sh
lsusb                       # the device should be listed (package usbutils)
ls /dev/ttyACM*             # serial ports of the board
```

## Access without sudo

Attached devices are owned by root by default.

- **Serial ports**: add yourself to `dialout` and start a new WSL session:
  `sudo usermod -aG dialout $USER`
- **J-Link**: install the SEGGER J-Link software for Linux (the `.deb`). It installs udev rules
  (`/etc/udev/rules.d/99-jlink.rules`) that give everyone access. udev works in WSL because `wsl.conf`
  turns on systemd.
- **Nordic devices** (dongles, PPK2): install Nordic's `nrf-udev` rules.

The rules in `linux/udev/` use `TAG+="uaccess"`, which needs a desktop login session. That does not exist in
WSL, so they are only installed on plain Linux.

## nrfutil and west flash

`nrfutil device` and `west flash` with the J-Link runner need the SEGGER J-Link software installed in WSL,
not only on Windows. Check with `nrfutil device list` once the board is attached.
