# common-settings

My shell, git and editor settings, shared between private and work computers.
The repo is a [chezmoi](https://www.chezmoi.io/) source directory.

## Principles

- **One slim setup** for every computer, private and work alike. Private and work are not separate
  files: the only difference is machine data (emails, which SSH keys to load), which is asked for at
  `chezmoi init` and stored locally in `~/.config/chezmoi/chezmoi.toml`.
- **Nothing secret or sensitive from work is committed**: no keys, no work email, no internal hostnames.
  Work SSH hosts go in `~/.ssh/config.local`, quick local shell additions in `~/.bashrc.local`.
- Private things I want to reach from every computer (such as `andreas-ubuntu` over Tailscale) are in the
  repo. The repo is private; if it is ever made public, move those to local config first.

## What goes where

| File (target) | WSL | Windows | Linux | Notes |
|---|:-:|:-:|:-:|---|
| `~/.bashrc`, `~/.bash/*.sh`, `~/.profile` | ✅ | – | ✅ | WSL and Linux parts via template |
| `~/.gitconfig`, `~/.config/git/identity-work` | ✅ | ✅ | ✅ | Credential helper, autocrlf and lfs per environment |
| `~/.tigrc` | ✅ | – | ✅ | |
| `~/.ssh/config` | ✅ | ✅ | ✅ | Private hosts. Work hosts in `config.local` (see `config.local.example`) |
| `~/bin/` (`git-identity`, `merge_compile_commands.py`) | ✅ | – | ✅ | |
| `/etc/wsl.conf` (`wsl/`) | ✅ | – | – | Run script, sudo |
| `%USERPROFILE%\.wslconfig` | – | ✅ | – | Settings for the WSL VM |
| Windows Terminal settings (`windows/`) | – | ✅ | – | Run script |
| "Open with VS Code" `.reg` files (`windows/`) | – | ✅ | – | Run script, admin |
| `windows/winget.json` | – | ✅ | – | Run script, same slim list on work and private |
| udev rules (`linux/udev/`) | – | – | ✅ | Run script, sudo |
| `reference/vscode/` | – | – | – | Reference only, never installed. VS Code Settings Sync does the syncing |
| `docs/` | – | – | – | Documentation |

Repo layout: the dotfiles are in `home/` (see `.chezmoiroot`), with chezmoi names (`dot_bashrc.tmpl`
becomes `~/.bashrc`). Run scripts are in `home/.chezmoiscripts/` and run again when their input changes.

## Installing

### Windows + WSL

1. In PowerShell on Windows:
   ```powershell
   winget install twpayne.chezmoi
   chezmoi init --apply git@github.com:petterssonandreas/common-settings.git
   ```
   This installs the programs in `windows/winget.json`, `.gitconfig`, `.ssh/config`, `.wslconfig`,
   the Windows Terminal settings and the Explorer menu entries (asks for admin).
2. `wsl --install -d Ubuntu-24.04`
3. In WSL:
   ```sh
   sh -c "$(curl -fsLS get.chezmoi.io)" -- -b ~/.local/bin init --apply git@github.com:petterssonandreas/common-settings.git
   ```
   This installs the shell setup and packages (asks for sudo), and writes `/etc/wsl.conf`.
   Run `wsl --shutdown` in Windows afterwards so `wsl.conf` takes effect.

The repo is private: on a new computer without an SSH key on GitHub, use the HTTPS URL
(`https://github.com/petterssonandreas/common-settings.git`) instead. On Windows, Git Credential Manager
asks you to sign in.

To have the checkout in `~/common-settings` instead of `~/.local/share/chezmoi`, clone it there first and
run `chezmoi init --apply --source ~/common-settings`.

### Plain Linux

Step 3 above. Then log out and in again, so the `dialout` group takes effect.

### Windows only

Step 1 above.

### On a work computer

- At `chezmoi init`: give the work email and the work git server (e.g. `dev.azure.com`), and choose
  `work` as the default identity.
- Put work hosts in `~/.ssh/config.local` (see `~/.ssh/config.local.example`).
- Check the email in a work repo with `git whoami`, and existing repos with `git-identity` (below).

## Git identity: private or work

- Repos with a remote on the work git server get the work email automatically (`includeIf` in
  `~/.gitconfig`). All other repos get the default identity of the computer.
- `git whoami` shows which name and email are used, and from which file.
- `git use-work` / `git use-private` set the email for the current repo only.
- `git-identity [--fix] [dir]` lists the repos under `~/work` (or `dir`) with kind, email and where it
  comes from, flags repos whose email does not match the remote, and counts commits made with the private
  email in work repos. `--fix` sets the right email locally. Old commits are not rewritten: if the log
  should show the right email, add a `.mailmap` in that repo.
- Strict mode (`strictIdentity` at init): no global email, so git refuses to commit until
  `git use-work` or `git use-private` has been run in the repo.

## Everyday chezmoi

| Command | Does |
|---|---|
| `chezmoi diff` | Show what `apply` would change |
| `chezmoi apply` | Install the files and run changed run scripts |
| `chezmoi apply --exclude=scripts` | Install the files only |
| `chezmoi edit ~/.bashrc` | Edit the source of a target file |
| `chezmoi re-add` | Copy local changes in target files back to the repo (not templates) |
| `chezmoi update` | `git pull` in the repo and apply |
| `chezmoi init` | Ask again for machine data that is missing, e.g. after a new question was added |
| `chezmoi cd` | Open a shell in the source directory |

Windows Terminal writes its settings when you change them in the UI. To keep a change, copy
`%LOCALAPPDATA%\Packages\Microsoft.WindowsTerminal_8wekyb3d8bbwe\LocalState\settings.json` to
`windows/terminal-settings.json`.

## Installed when needed

Not part of the setup, installed per computer and project:

- **Linux / WSL**: clangd (`apt install clangd`, see [docs/clangd-zephyr.md](docs/clangd-zephyr.md)),
  nvm and node, nrfutil (with `sdk-manager` for NCS; set `ncsVersion` at init to get `ncs-env`)
- **Windows**: KiCad, SEGGER J-Link, nRF Connect for Desktop, Docker Desktop, CMake, LLVM, Arm GNU
  toolchain and similar. VS Code installed machine-wide (`winget install Microsoft.VisualStudioCode
  --scope machine`) if the "Open with VS Code" menu is wanted

## Docs

- [docs/clangd-zephyr.md](docs/clangd-zephyr.md): clangd with Zephyr / nRF Connect SDK in VS Code
- [docs/wsl-usb.md](docs/wsl-usb.md): J-Link and nRF boards in WSL via usbipd-win
- [docs/linux-setup.md](docs/linux-setup.md): udev rules, serial ports and desktop specifics on plain Linux
- [improvements.md](improvements.md): the plan this setup was built from
