# common-settings
A place for me to keep settings and files that I want to use in multiple projects and setups.

The repo is a [chezmoi](https://www.chezmoi.io/) source directory. The dotfiles live in `home/`
(see `.chezmoiroot`). Machine-specific data (emails, SSH keys to load, NCS version) is asked for at
`chezmoi init` and stored locally in `~/.config/chezmoi/chezmoi.toml`, never in the repo.

```sh
chezmoi init --apply git@github.com:petterssonandreas/common-settings.git
```

Outside `home/`, not installed by chezmoi directly: `windows/`, `wsl/`, `reference/`, `docs/`.
See `improvements.md` for the full plan.
