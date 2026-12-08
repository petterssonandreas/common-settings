# clangd with Zephyr / nRF Connect SDK in VS Code

The standard C/C++ extension in VS Code has trouble finding all includes and going to the right
definition in Zephyr projects. [clangd](https://clangd.llvm.org/) works much better, using the
`compile_commands.json` from the build.

## Install clangd

**Linux / WSL**: `sudo apt install clangd`. Ubuntu's own version is fine. For the latest, use the
packages from [apt.llvm.org](https://apt.llvm.org/), which install a `clangd-<version>` binary; point
`clangd.path` at it, or link it as `clangd`. Check with `clangd --version`.

**Windows**: `winget install LLVM.LLVM`, or let the VS Code extension download clangd when it asks.

## Get NCS and its toolchain

Install the nRF Connect SDK with nrfutil:

```sh
nrfutil install sdk-manager
nrfutil sdk-manager config install-dir set ~/work/ncs/sdk-install   # optional, default is ~/ncs
nrfutil sdk-manager search
nrfutil sdk-manager install v3.4.2
```

With `ncsVersion` set at `chezmoi init`, `ncs-env` in a shell sets up the toolchain and Zephyr environment
for that version (it runs `nrfutil sdk-manager toolchain env` and sources `zephyr-env.sh`).

The compilers end up in the toolchain directory, under `opt/zephyr-sdk/gnu/arm-zephyr-eabi/bin/`. To see
the exact path: `nrfutil sdk-manager toolchain env --as-script sh --ncs-version v3.4.2 | grep PATH`.

## Get compile commands from the build

Make west / CMake write `compile_commands.json`. From inside the west workspace:

```sh
west config build.cmake-args -- -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
```

This adds a config to `.west/config`. Build as usual and check that the build folder has a
`compile_commands.json`.

If you use a CMake cache file for the arguments (`.west/config` with `cmake-args = -C path/to/my_cache.cmake`),
put this in `my_cache.cmake` instead:

```cmake
set(CMAKE_EXPORT_COMPILE_COMMANDS ON CACHE BOOL "")
```

## Use clangd in VS Code

Disable the standard C/C++ extension (`ms-vscode.cpptools`) for the workspace and install
[clangd](https://marketplace.visualstudio.com/items?itemName=llvm-vs-code-extensions.vscode-clangd)
(`llvm-vs-code-extensions.vscode-clangd`).

clangd looks for `compile_commands.json` in the folder opened in VS Code and its parents. Either link it
there:

```sh
ln -s my-app/build/compile_commands.json compile_commands.json
```

or point clangd at the build folder with `--compile-commands-dir=my-app/build`.

Settings (`clangd.arguments`):

- `--background-index`: index the whole project in the background
- `--header-insertion=never`: no automatic `#include` on completion
- `--query-driver=<glob>`: let clangd ask the cross compiler for its system includes (standard library
  headers and built-in defines). Without it, headers like `<stdint.h>` or `<string.h>` may not be found.
  The glob must match the compiler path in `compile_commands.json`:
  - Linux / WSL, NCS toolchain: `--query-driver=**/arm-zephyr-eabi-*`
  - Linux, Arm GNU toolchain: `--query-driver=**/arm-none-eabi-*`
  - Windows, Zephyr SDK: `--query-driver=C:\zephyr-sdk\zephyr-sdk-*\arm-zephyr-eabi\bin\arm-zephyr-eabi-*`
  - Windows, Arm GNU toolchain: `--query-driver=C:\arm\*\bin\arm-none-eabi-*`

  Several globs can be given comma-separated.

`--cross-file-rename` is gone from clangd: renaming across files is always on now, so remove that argument
from old settings.

## Ignore unknown compiler flags

clangd may report that it does not know some GCC flags. Remove them in clangd's config file:

```yaml
CompileFlags:
  Remove: [-mfp16-format=ieee, -fno-reorder-functions]
```

The file is `config.yaml` in clangd's user config folder:

- Linux / WSL: `~/.config/clangd/config.yaml`
- Windows: `%LOCALAPPDATA%\clangd\config.yaml`

A `.clangd` file in the project root with the same content works too, for one project only.
See <https://clangd.llvm.org/config> for more.
