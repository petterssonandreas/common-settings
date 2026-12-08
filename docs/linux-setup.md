# Plain Linux: hardware and desktop

Things on a plain Linux install (no WSL) beyond what chezmoi sets up in `~`.

## What the run scripts do

`chezmoi apply` runs these (they ask for sudo):

- `install-packages`: the slim package list, fzf from upstream, and builds `git-credential-libsecret`
  from the sources that come with git. `~/.gitconfig` uses it as credential helper, so HTTPS passwords and
  tokens are stored in the desktop keyring (GNOME Keyring / KWallet).
- `udev`: installs `linux/udev/*.rules` to `/etc/udev/rules.d/`, reloads udev and adds you to `dialout`.

Log out and in again after the first run, so the `dialout` group takes effect. Check with `id`.

## USB debug probes (udev)

`linux/udev/60-debug-probes.rules` gives the logged-in user access (`TAG+="uaccess"`) to:

| Vendor | VID | Devices |
|---|---|---|
| SEGGER | `1366` | J-Link, also the on-board debugger of Nordic DKs |
| Nordic Semiconductor | `1915` | nRF dongles, PPK2 |
| STMicroelectronics | `0483` | ST-LINK |
| Arm | `0d28` | CMSIS-DAP / DAPLink |

It also stops ModemManager from probing their serial ports, which can otherwise block the port for a few
seconds after plugging in.

To add a device: find its VID:PID with `lsusb`, add a line to the rules file, and run `chezmoi apply`
(the script runs again when the rules change). Unplug and plug the device in again.

The SEGGER J-Link `.deb` and Nordic's `nrf-udev` install their own rules too. They do not conflict
with these.

## Serial ports

`/dev/ttyACM*` and `/dev/ttyUSB*` belong to the group `dialout`. If a port is busy right after plugging in,
it is usually ModemManager: add the device to the rules above, or `sudo systemctl disable --now ModemManager`
if no modem is used.

## Desktop

- `alert` (in `.bashrc`, plain Linux only) shows a notification when a long command is done:
  `make; alert`.
- `core.editor` in git is `code --wait` if VS Code was installed when `chezmoi apply` ran, otherwise
  `vim`. Run `chezmoi apply` again after installing VS Code.
- Terminal config (GNOME Terminal, Alacritty, WezTerm) is not part of the setup yet.
