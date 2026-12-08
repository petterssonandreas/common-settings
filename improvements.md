# Förbättringsplan för common-settings

Underlaget är en jämförelse mellan repot (`master`, `8b8e5b8`) och den här datorns faktiska setup
(Windows 11 + WSL2 / Ubuntu 24.04, december 2026). **Datorn är source of truth.** Repot är på flera
ställen utdaterat, med Cygwin-rester och vendrade filer från 2022–2025.

Cygwin på den här datorn är inte uppdaterad, så den räknas inte som källa. Cygwin stöds inte framåt.

## Syfte och principer

- Repot används på **både privata datorer och jobbdatorer**. Samma repo och samma installation, med en
  **slimmad** gemensam setup i stället för en bred.
- **Inget hemligt eller känsligt från jobbet committas**: nycklar, jobbmejl, interna hostnamn och liknande.
  Sådant anges per dator när chezmoi installeras och sparas lokalt i `~/.config/chezmoi/chezmoi.toml`.
- Privata saker som jag själv vill nå från alla datorer (till exempel min Ubuntu-maskin via Tailscale) får ligga i repot.
  Repot är privat på GitHub. Om det någon gång görs publikt måste privata hostnamn och IP:n flyttas till lokal config.

## Beslut (2026-12-08)

| # | Fråga | Beslut |
|---|---|---|
| 1 | Hur installeras filerna? | **chezmoi**. Repot blir chezmoi:s källkatalog (se fas 7) |
| 2 | VS Code | `settings.json` och `keybindings.json` sparas **bara som referens**. chezmoi installerar dem inte |
| 3 | Claude Code-konfig | **Tas inte med**. Lite är generellt, och Claude Code skriver själv till filerna |
| 4 | GPG / signering | Inte nu. **Ta bort `GPG_TTY`** |
| 5 | Jobbspecifik konfig | Avgjort per punkt. Se fas 10 |
| 6 | `origin/consid` | Allt önskat är redan mergat. **Grenen ligger kvar som historik** och behöver ingen åtgärd |

---

## 0. Miljöer: vad är vad

Varje punkt i planen är märkt med var den gäller:

| Märkning | Betyder | Installeras i |
|---|---|---|
| **[Gemensam]** | Gäller både WSL och ren Linux (bash, git, tig, fzf…) | `~` i Linux-miljön |
| **[WSL]** | Bara när Linux körs under WSL | `~` eller `/etc` i WSL-distron |
| **[Windows]** | Windows-värden, både den som kör WSL och en fristående Windowsmaskin | `%USERPROFILE%`, `%APPDATA%` och registret |
| **[Linux]** | Ren Linux-installation, utan Windows under | `~`, `/etc` och udev |
| **[Maskin]** | Unikt för en viss dator, eller känsligt (jobb). Versioneras inte | `~/.config/chezmoi/chezmoi.toml`, `~/.ssh/config.local`, `~/.bashrc.local` |

Grundregel: **[Gemensam]** får aldrig anta `/mnt/c`, Windows-sökvägar eller att `code` är en Windows-binär.
WSL och ren Linux skiljs åt med chezmoi-mallar (se 7.2). Privat och jobb skiljs **inte** åt i filerna. Det
enda som skiljer är maskindata: mejladresser och vilka nycklar som laddas.

### Vilka filer som behövs var

| Fil (mål) | WSL | Windows | Linux | Kommentar |
|---|:-:|:-:|:-:|---|
| `~/.bashrc` + `~/.bash/*.sh` | ✅ | – | ✅ | Gemensam bas. WSL- och Linux-delar via mall |
| `~/.profile` | ✅ | – | ✅ | |
| `~/.gitconfig` | ✅ | ✅ | ✅ | Samma mall. Credential helper, autocrlf och lfs styrs per miljö. Identitet enligt 3.6 |
| `~/.tigrc` | ✅ | (✅) | ✅ | Bara om tig används i Git for Windows |
| `~/.ssh/config` (utan nycklar) | ✅ | ✅ | ✅ | Privata hosts i repot. Jobbhosts i `config.local` |
| `~/bin/*` (`merge_compile_commands.py`, `git-identity`) | ✅ | – | ✅ | |
| `/etc/wsl.conf` | ✅ | – | – | Via run-skript med sudo (chezmoi hanterar bara `~`) |
| `%USERPROFILE%\.wslconfig` | – | ✅ | – | Styr WSL-VM:en |
| Windows Terminal `settings.json` | – | ✅ | – | |
| `*.reg` (Open with VS Code) | – | ✅ | – | Importeras via run-skript |
| `winget.json` | – | ✅ | – | En slimmad lista, samma på jobb och privat |
| `linux/udev/*.rules` | – | – | ✅ | Via run-skript med sudo |
| `reference/vscode/*` | – | – | – | **Bara referens**. Installeras inte |
| `docs/` | – | – | – | Dokumentation |

---

## 1. Nuläge

### 1.1 Filer i repot jämfört med datorn
| Fil i repot | Miljö | På datorn | Status |
|---|---|---|---|
| `.bashrc` | Gemensam + WSL | `~/.bashrc` (kopia, ingen symlänk) | **Avviker**: datorn har nyare innehåll |
| `.profile` | Gemensam | `~/.profile` | **Avviker**: repot sätter `sv_SE.UTF-8`, som inte är genererad |
| `.gitconfig` | Gemensam | `~/.gitconfig` | Samma innehåll, olika ordning. Trasig credential helper och trasigt tema (se 3.6) |
| `.tigrc` | Gemensam | saknas i `~` | Används inte. Är i princip en kopia av `/etc/tigrc` |
| `.git-prompt.sh` | Gemensam | sourcas från repot | Finns redan i systemet: `/usr/lib/git-core/git-sh-prompt` |
| `git-completion.bash` | Gemensam | sourcas från repot | Finns redan via bash-completion |
| `tig-completion.bash` | Gemensam | sourcas från repot | Finns redan via bash-completion |
| `fzf-*.bash` | Gemensam | sourcas från repot | fzf 0.74.5 kan generera dessa: `eval "$(fzf --bash)"` |
| `bin/diff-highlight` | Gemensam | används inte | Ersatt av delta |
| `merge_compile_commands.py` | Gemensam | – | Fungerar. Fel shebang och inte körbar |
| `vscode/*.json` | Windows | `%APPDATA%\Code\User\` | **Avviker** kraftigt. Snippets saknas |
| `open_with_vs_code*.reg` | Windows | – | Relevanta, men odokumenterade |
| `clangd-zephyr.md` | Dokumentation | – | Förlegad (clang-12, NCS v2.4.0) |
| `README.md` | – | – | Två rader |

### 1.2 Används på datorn men saknas i repot
| Vad | Miljö | Var den ligger |
|---|---|---|
| `wsl.conf` (`systemd=true`, `default=andreas`) | WSL | `/etc/wsl.conf` |
| `.wslconfig` (`networkingMode=mirrored`, `sparseVhd=true`) | Windows | `C:\Users\AndreasPettersson\.wslconfig` |
| Windows Terminal-inställningar | Windows | `%LOCALAPPDATA%\Packages\Microsoft.WindowsTerminal_8wekyb3d8bbwe\LocalState\settings.json` |
| Git for Windows-config (`autocrlf = true`, lfs, samt gammal svab-data som ska bort) | Windows | `C:\Users\AndreasPettersson\.gitconfig` |
| VS Code-snippets `c.json`, `cpp.json` | Windows | `%APPDATA%\Code\User\snippets\` |
| SSH-hosts `andreas-ubuntu` och Tailscale-IP:n (bara i VS Code i dag) | Alla | VS Code `remote.SSH.*` |
| Installerade Windowsprogram | Windows | `winget export` |
| Alias `gdo-files`, `gdo-status`; större historik med `erasedups` | Gemensam | `~/.bashrc` |
| keychain med nyckellista | Maskin | `~/.bashrc` |
| `ncs-env()` (NCS v3.4.2 via nrfutil), `~/opt/rl78-elf/bin` i PATH | Maskin | `~/.bashrc` |
| `WSL` i PS1 | WSL | `~/.bashrc` |

---

## 2. Arbetsordning

Varje steg blir en egen commit.

1. **Synka in** datorns nuvarande filer som de är (fas 3–6). Då blir repot ett korrekt fotografi av datorn.
   Det här steget kan göras innan chezmoi införs.
2. **Gör om repot till chezmoi-källa** (fas 7): byt namn på filerna enligt chezmoi-konventionen och lägg till mallar.
3. **Rensa** vendrade filer, döda rader och Cygwin-rester (fas 3).
4. **Git-identitet** för jobb och privat (fas 3.6). Rätta befintliga jobbrepon.
5. **Run-skript** för det chezmoi inte hanterar direkt: paket, `/etc/wsl.conf`, udev, winget och `.reg` (fas 7.4).
6. **Dokumentera** (fas 8).
7. **Verifiera** per miljö (fas 9).

---

## 3. [Gemensam] WSL + ren Linux

### 3.1 `bashrc`: ta in från datorn
- `HISTCONTROL=ignoreboth:erasedups`, `HISTSIZE=2000`, `HISTFILESIZE=4000`
- Aliasen `gdo-files`, `gdo-status`
- Normalisera indenteringen (tabbar och mellanslag skiljer sig mellan repo och dator)

### 3.2 `bashrc`: ta bort
- **`export GPG_TTY=$(tty)`** (beslut 4)
- Alla utkommenterade Cygwin-rader (`cygpath`, `my_prompt`, `PROMPT_COMMAND` med `\e]9;9;`)
- `# alias python3='python3.12'` och det utkommenterade direnv-blocket
- Det utkommenterade `~/.fzf.bash`-blocket
- `export PATH=~/.cargo/bin:$PATH`: cargo är inte installerat. Gör raden villkorlig
- Dubbel `~/.local/bin` (den sätts redan i `profile`)
- Hårdkodade `/home/andreas/...`: använd `$HOME`

### 3.3 Ersätt vendrade filer med systemets
| Ta bort | Ersätt med |
|---|---|
| `.git-prompt.sh` | `source /usr/lib/git-core/git-sh-prompt` |
| `git-completion.bash`, `tig-completion.bash` | Laddas redan av bash-completion. Raderna kan tas bort |
| `fzf-completion.bash`, `fzf-key-bindings.bash` | `eval "$(fzf --bash)"` (kräver fzf ≥ 0.48). Testa att `_fzf_setup_completion path code` fortfarande fungerar |
| `bin/diff-highlight` | Ta bort |

### 3.4 Buggar och småfix
- `gh()` i `git_fuzzy.sh` **skuggar GitHub CLI**. Byt namn till `glog()` eller liknande.
- `mydeltagitdiff`: `if ! $(git rev-parse ...)` kör utdata som kommando, och `$*` är okvoterat.
  Det är enklare att sätta `core.pager = delta` i gitconfig. Då blir `gd` bara `git diff`.
- `merge_compile_commands.py`: ändra `#!/usr/bin/env python` → `python3` och lägg den som `bin/executable_merge_compile_commands.py`.

### 3.5 `profile`
- Ta bort `LANG`/`LC_ALL=sv_SE.UTF-8`. Den locale:n är inte genererad (`locale -a`), så perl och andra varnar.
  Om svenskt format önskas: kör `locale-gen sv_SE.UTF-8` och sätt bara `LC_TIME` och liknande, aldrig `LC_ALL`.

### 3.6 `gitconfig` (mall för alla tre miljöerna)

**Identitet: privat eller jobb (beslut 10c)**

Målet är att det ska vara enkelt att välja mejl i både nya och befintliga repon, och svårt att råka committa
med fel adress.

1. **Mejladresserna anges vid `chezmoi init`** (`privateEmail`, `workEmail`, samt `workRemotePattern`, till
   exempel `dev.azure.com`). De sparas lokalt i `chezmoi.toml`. Jobbmejlet committas aldrig. På en privat dator
   kan `workEmail` lämnas tom.
2. **Automatiskt val efter remote** med `includeIf` (kräver git ≥ 2.36, datorn har 2.43):
   ```ini
   [includeIf "hasconfig:remote.*.url:*{{ .workRemotePattern }}*/**"]
       path = ~/.config/git/identity-work
   ```
   Repon som klonas från jobbets Git-server får jobbmejl utan att man behöver göra något. Allt annat får standardidentiteten.
3. **Standardidentitet per dator**: på en jobbdator är standard jobbmejlet, på en privat dator privatmejlet
   (`defaultIdentity` i chezmoi-data).
4. **Manuellt val per repo**, när automatiken inte räcker (till exempel ett privat repo på en jobbdator):
   - `git use-work` / `git use-private`: alias som sätter `user.email` lokalt i repot
   - `git whoami`: visar vilket mejl och namn som används, och varifrån (`git config --show-origin user.email`)
5. **Befintliga repon**: skriptet `git-identity` (i `~/bin`) listar alla repon under `~/work` (eller en
   angiven katalog) med remote och mejl, och flaggar dem där mejlet inte matchar remoten. Med `--fix` sätter det rätt
   mejl. Det rättar inte gamla commits. Det görs separat och bara om du vill (se fas 10c).
6. Valfritt strikt läge: `user.useConfigOnly = true` och inget globalt mejl. Då vägrar git att committa tills
   identiteten är vald. Kan sättas per dator.

**Övrigt**
- Credential helper sätts **per miljö i mallen**. WSL använder Windows GCM, Windows `manager` och Linux libsecret
  (se 4.2, 5.4, 6.1). Dagens värde (libsecret under `/usr/share/doc/...`) är trasigt, eftersom där bara finns källkod.
- `syntax-theme = Monokai Extended Mod` **finns inte** i delta. Välj ett inbyggt tema (till exempel `Monokai Extended`),
  eller lägg in en egen `.tmTheme` och kör `bat cache --build` i ett run-skript.
- Ta bort platshållaren `[include] path = C:/Windows/path/to/delta.gitconfig`.
- Ingen signering just nu (beslut 4).
- Moderna standardvärden att överväga: `push.autoSetupRemote = true` (ersätter `upstreampush`),
  `init.defaultBranch`, `pull.rebase`, `rerere.enabled`, `merge.conflictStyle = zdiff3` och `diff.colorMoved`.

### 3.7 `tigrc`
Används inte i dag. Krymp den från 472 rader till bara skillnaderna mot `/etc/tigrc` (tab-size 4, datumformat).

### 3.8 `ssh/config` (beslut 10a, 10b, 10f)
WSL har ingen `~/.ssh/config` i dag. Skapa en:
```
Include config.local              # jobbhosts och maskinspecifikt, versioneras inte

Host andreas-ubuntu               # privat, via Tailscale
    HostName <tailscale-ip eller MagicDNS-namn>
    User andreas

Host *
    AddKeysToAgent yes
```
- **Privata hosts** (`andreas-ubuntu` och Tailscale-IP:n) ligger i repot, så att de kan nås från alla datorer.
  Använd gärna Tailscales MagicDNS-namn i stället för IP, eftersom IP:n kan ändras.
- **Jobbhosts** (Azure DevOps med jobbnyckel, interna servrar) läggs i `~/.ssh/config.local`. Repot har bara en
  mall (`config.local.example`) utan riktiga namn.
- **Nycklar committas aldrig.** Listan över nycklar som keychain ska ladda är chezmoi-data per dator
  (`sshKeys`, till exempel `id_ed25519 id_ed25519_kiosk id_rsa_consid` här).

---

## 4. [WSL] Bara när Linux körs under WSL

### 4.1 `/etc/wsl.conf`
Versionera `[boot] systemd=true` och `[user] default=andreas`. Installeras via ett `run_onchange_`-skript med sudo.
Kör `wsl --shutdown` efteråt.

### 4.2 WSL-delen av bashrc och gitconfig
- `WSL` i PS1. Sätts av mallen i stället för att hårdkodas.
- Git credential helper → Windows GCM: `"/mnt/c/Program Files/Git/mingw64/bin/git-credential-manager.exe"`.
  Den finns installerad.
- `core.editor = code --wait` fungerar eftersom `code` finns via Windows-PATH.
- `alert` (notify-send) fungerar inte i WSL. Definiera den inte här.
- `~/.aws` och `~/.azure` (symlänkar till Windows) **hanteras inte nu** (beslut 10e).

### 4.3 USB och debug
J-Link och nRF-kort når WSL via **usbipd-win** (installerat på Windows). Dokumentera `usbipd bind`/`attach`
i `docs/wsl-usb.md`.

---

## 5. [Windows] Windows-värden

Gäller både värden för WSL och en fristående Windowsmaskin. chezmoi körs **direkt på Windows**, med en egen
klon av repot, och använder samma mallar med `{{ if eq .chezmoi.os "windows" }}`.

### 5.1 `.wslconfig` → `%USERPROFILE%\.wslconfig`
Styr WSL-VM:en (gäller alla distros): `networkingMode=mirrored`, `sparseVhd=true`. Behövs bara på Windows med WSL.

### 5.2 VS Code (beslut 2: bara referens)
- Kopiera `settings.json`, `keybindings.json` och snippets (`c.json`, `cpp.json`) från datorn till
  `reference/vscode/`. Lägg också till `extensions.txt` (`code --list-extensions`).
- `reference/` ligger i `.chezmoiignore` och installeras inte. Settings Sync i VS Code sköter själva synken.
- I VS Code: ändra `remote.SSH.configFile` från Cygwin-sökvägen till `%USERPROFILE%\.ssh\config`. Den hanteras av
  chezmoi (3.8), och `andreas-ubuntu` finns då där.

### 5.3 Windows Terminal
Spara `settings.json`. Städa samtidigt dubbletterna i terminalen: det finns tre Ubuntu-profiler (`Ubuntu`,
`Ubuntu-24.04`, `Ubuntu 24.04.1 LTS`) och en Cygwin-profil som kan tas bort. Målsökvägen innehåller
paket-id:t, så använd en mall eller ett run-skript som kopierar filen.

### 5.4 `.gitconfig` på Windows
Samma mall och samma identitetslogik (3.6) som i Linux, med Windows-grenen: `autocrlf = true`,
`credential.helper = manager` och `[filter "lfs"]`.
**Ta bort** det gamla från den nuvarande filen (beslut 10d): `andreas.pettersson@svab.se`, `gui.recentrepo = C:/work/svab/...`
och de tomma `sourcetree`-verktygen.

### 5.5 Registerfiler
Behåll dem i `windows/`. Importera dem via ett `run_once_`-skript (`reg import`). De är UTF-16 och hårdkodar
`C:\Program Files\Microsoft VS Code`.

### 5.6 winget (beslut 10g)
En **gemensam, slimmad** lista för både jobb och privat. Börja från `winget export` och behåll bara det som alltid
behövs, till exempel Git, VS Code, Windows Terminal, 7-Zip, Tailscale och usbipd-win. Projektspecifika verktyg
(KiCad, SEGGER, nRF Connect, Docker) installeras manuellt vid behov och listas i README i stället för i
`winget.json`. Installeras via `run_onchange_`-skript (`winget import`).

---

## 6. [Linux] Ren Linux, utan Windows

### 6.1 Linux-delen av bashrc och gitconfig
- Git credential helper: kompilera libsecret (`sudo make -C /usr/share/doc/git/contrib/credential/libsecret`)
  eller installera `git-credential-manager` för Linux. Det görs i ett run-skript.
- `core.editor`: `code --wait` om VS Code finns, annars `vim`/`nano`.
- `alert` (notify-send): behåll den här, eftersom den fungerar med skrivbordsmiljö.

### 6.2 Hårdvara
- `linux/udev/`: regler för SEGGER J-Link, Nordic och andra USB-debuggrar. Installeras via run-skript med sudo.
- `sudo usermod -aG dialout $USER` för seriella portar.
- Dokumentera i `docs/linux-setup.md`.

### 6.3 Terminal
Valfritt: config för den terminal som används (GNOME Terminal, Alacritty eller WezTerm).

---

## 7. chezmoi (beslut 1)

### 7.1 Upplägg
- Repot `common-settings` blir chezmoi:s källkatalog: `chezmoi init git@github.com:petterssonandreas/common-settings.git`
  eller `sourceDir = "~/common-settings"` i `chezmoi.toml`.
- Filer byter namn enligt chezmoi: `.bashrc` → `dot_bashrc.tmpl`, `.gitconfig` → `dot_gitconfig.tmpl` och så vidare.
- `.chezmoiroot` gör att själva dotfilerna ligger i `home/`, medan `docs/`, `reference/`, `windows/` och `linux/`
  hålls utanför.
- **Maskindata** frågas efter vid `chezmoi init` via `.chezmoi.toml.tmpl` (`promptStringOnce` och `promptBoolOnce`)
  och sparas lokalt i `~/.config/chezmoi/chezmoi.toml`:

  | Nyckel | Exempel | Används till |
  |---|---|---|
  | `name` | Andreas Pettersson | git |
  | `privateEmail` | (privat) | git |
  | `workEmail` | (tom på privat dator) | git, aldrig i repot |
  | `workRemotePattern` | `dev.azure.com` | `includeIf` i git |
  | `defaultIdentity` | `work` / `private` | standardmejl i git |
  | `sshKeys` | `id_ed25519 …` | keychain |
  | `ncsVersion` | `v3.4.2` (tom = ingen `ncs-env`) | bashrc |

- `~/.bashrc.local` behålls som en sista utväg för snabba lokala tillägg (sourcas om den finns), till exempel
  `~/opt/rl78-elf/bin`.
- Kryptering (age) behövs inte så länge känsliga saker hålls lokalt. Det är ett alternativ om det blir aktuellt senare.

### 7.2 Miljödetektering i mallar
```
{{ $wsl := and (eq .chezmoi.os "linux") (.chezmoi.kernel.osrelease | lower | contains "microsoft") }}
{{ if $wsl }} … WSL … {{ else if eq .chezmoi.os "linux" }} … ren Linux … {{ else if eq .chezmoi.os "windows" }} … {{ end }}
```
`.chezmoiignore` styr också per miljö, till exempel att `.wslconfig` bara installeras på Windows och `.bashrc` inte där.

### 7.3 Föreslagen layout
```
common-settings/
├── .chezmoiroot              # innehåller "home"
├── README.md
├── home/
│   ├── .chezmoi.toml.tmpl    # frågor vid init (se 7.1)
│   ├── .chezmoiignore        # per miljö
│   ├── dot_bashrc.tmpl
│   ├── dot_profile
│   ├── dot_bash/             # aliases.sh, git_fuzzy.sh
│   ├── dot_gitconfig.tmpl
│   ├── dot_config/git/identity-work.tmpl
│   ├── dot_tigrc
│   ├── private_dot_ssh/config, config.local.example
│   ├── bin/executable_merge_compile_commands.py, executable_git-identity
│   ├── dot_wslconfig         # bara Windows
│   └── .chezmoiscripts/
│       ├── linux/run_onchange_install-packages.sh.tmpl
│       ├── linux/run_onchange_wsl-conf.sh.tmpl      # bara WSL
│       ├── linux/run_onchange_udev.sh.tmpl          # bara ren Linux
│       └── windows/run_onchange_winget.ps1.tmpl, run_once_reg-import.ps1, run_onchange_terminal.ps1.tmpl
├── windows/                  # winget.json, *.reg, terminal-settings.json
├── wsl/                      # wsl.conf
├── linux/udev/
├── reference/vscode/         # bara referens (beslut 2)
└── docs/                     # clangd-zephyr.md, wsl-usb.md, linux-setup.md
```

### 7.4 Run-skript
- `install-packages`: en **slimmad** apt-lista (git, tig, git-delta, keychain, ripgrep, bash-completion), samt fzf
  från upstream. Utvecklingsverktyg som clangd, nvm/node och nrfutil installeras vid behov och dokumenteras i README.
- `wsl-conf` (WSL) och `udev` (Linux) behöver sudo.
- `winget`, `reg-import` och `terminal` (Windows) använder PowerShell.

---

## 8. Dokumentation

### 8.1 README
- Syfte och principer (privat och jobb, inget känsligt), samt miljötabellen från fas 0.
- Bootstrap per miljö:
  - **Windows + WSL**: `winget install twpayne.chezmoi` → `chezmoi init --apply <repo>` i Windows →
    `wsl --install` → i WSL: `sh -c "$(curl -fsLS get.chezmoi.io)" -- init --apply <repo>`
  - **Ren Linux**: samma kommando som i WSL, sedan logga ut och in (dialout)
  - **Bara Windows**: bara Windows-steget
- **Efter installationen på en jobbdator**: lägg jobbhosts i `~/.ssh/config.local` och kontrollera mejlet med
  `git whoami` i ett jobbrepo.
- Vanliga chezmoi-kommandon: `chezmoi diff`, `apply`, `re-add`, `edit`, `update`.
- Verktyg som installeras vid behov: clangd, nvm/node, nrfutil, KiCad, SEGGER, nRF Connect och Docker.

### 8.2 `docs/clangd-zephyr.md`, skriv om
- Ta bort clang-12 och `update-alternatives`-skriptet. Använd `apt install clangd` (datorn har clangd 23 från apt.llvm.org).
- `--cross-file-rename` är borttagen ur clangd.
- NCS via `nrfutil sdk-manager` i stället för `C:/ncs/...v2.4.0`.
- `--query-driver`: beskriv både Windows- och Linux-sökvägar.

### 8.3 Nya dokument
- `docs/wsl-usb.md`: usbipd-win för J-Link och nRF.
- `docs/linux-setup.md`: udev, dialout, desktopspecifika saker.

---

## 9. Verifiering per miljö

| Miljö | Kontroll |
|---|---|
| Alla | `chezmoi diff` är tom efter `apply`. `chezmoi doctor` utan fel. `bash -n` och `shellcheck` på shellfilerna. `git config --list --show-origin` utan fel. `delta` utan temavarning. `git grep` i repot hittar inga jobbmejl eller jobbhosts |
| Git-identitet | I ett jobbrepo (Azure DevOps-remote) ger `git whoami` jobbmejl. I ett GitHub-repo ger det standardidentiteten. `git use-private`/`use-work` byter. `git-identity ~/work` flaggar inget |
| WSL | Nytt skal: prompt med `WSL` och git-branch, Ctrl+R (fzf), completion för git, tig och make, `gd`/`gb`, `ncs-env`. `git push` över HTTPS (GCM). `ssh andreas-ubuntu` fungerar. Testinstallation i ny distro: `wsl --install -d Ubuntu-24.04 --name test` |
| Windows | `chezmoi apply` i Windows Sandbox eller på en testanvändare. `.wslconfig` och `.gitconfig` hamnar rätt, och svab-datan är borta. `.reg`-menyn fungerar. VS Code Remote-SSH hittar `andreas-ubuntu` |
| Linux | Docker- eller VM-test med Ubuntu: `chezmoi init --apply`. Inga `/mnt/c`-referenser i genererade filer. Credential helper via libsecret |

---

## 10. Jobb och privat: beslut per punkt

| # | Vad | Beslut | Var i planen |
|---|---|---|---|
| a | SSH-nycklar (`id_ed25519_kiosk`, `id_rsa_consid`, `id_ed25519_consid`) | Nycklar aldrig i repo. Nyckellistan till keychain är chezmoi-data | 3.8, 7.1 |
| b | SSH-hosts för jobbet | Bara i `~/.ssh/config.local`. Repot har en tom mall | 3.8 |
| c | Jobbrepon i `~/work/` (`consid-linkoping-office`, `lounger`, `rpi-conf-room`) committar med privat gmail | Jobbmejl automatiskt via remote, `git use-work`/`use-private` och `git-identity` för befintliga repon | 3.6 |
| d | svab-mejl och svab-repo i Windows-gitconfig | **Ta bort** (gammalt) | 5.4 |
| e | `~/.aws`, `~/.azure` | **Skippas för nu**. Okänt ursprung, troligen skapade av Docker Desktop eller ett CLI | – |
| f | `andreas-ubuntu` och Tailscale-IP:n | Privat och önskat från alla datorer, så den ligger **i repot** i `ssh/config` | 3.8, 5.2 |
| g | Windowsprogram | **En gemensam slimmad lista** för jobb och privat. Resten installeras vid behov | 5.6, 7.4 |

### Kvar att avgöra
- **10c, gamla commits**: commits som redan är gjorda med gmail i jobbrepona ligger kvar. Att skriva om historiken
  (`git filter-repo --mailmap`) kräver force-push till delade repon, så det är troligen inte värt det. Ett lättare
  alternativ är en `.mailmap` i respektive repo, så att loggen visar rätt mejl.
