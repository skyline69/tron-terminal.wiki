# Installation

## With the install script

The install script works on Linux and macOS. It installs tron for the current user:

```sh
curl -fsSL https://raw.githubusercontent.com/skyline69/tron-terminal/main/install.sh | bash
```

What it does:

1. It finds the source. If it runs from a checkout, it uses that checkout. If it runs from an unpacked release archive, it uses the prebuilt binary. Otherwise it clones the repository.
2. If tron is already installed, it compares the installed version with the new one, then asks before it upgrades, reinstalls or downgrades.
3. It checks for Rust 1.98 or newer and offers `rustup update stable` when your Rust is older.
4. On Linux, it checks for the Wayland, xkbcommon and fontconfig development files, a C compiler and `tic`. It offers to install the missing ones with dnf, apt, pacman or zypper.
5. It builds tron and installs it.

To run it from a checkout:

```sh
git clone https://github.com/skyline69/tron-terminal.git
cd tron-terminal
./install.sh
```

### What gets installed

**Linux**

| File | Location |
|---|---|
| Binary | `~/.local/bin/tron` |
| Desktop entry | `~/.local/share/applications/dev.tron.Terminal.desktop` |
| Icons | `~/.local/share/icons/hicolor/*/apps/dev.tron.Terminal.*` |
| AppStream metadata | `~/.local/share/metainfo/dev.tron.Terminal.metainfo.xml` |
| Completions | bash, zsh and fish, when those shells are installed |

After installing, the script refreshes the desktop database, the icon cache and
the KDE service cache. Application launchers, KRunner and GNOME search find tron
right away.

**macOS**

The script builds `tron.app` with an icon and installs it to `/Applications`,
or to `~/Applications` when `/Applications` is not writable. Spotlight and
Launchpad find it there. `~/.local/bin/tron` links to the binary inside the app.

### Options

| Option | Effect |
|---|---|
| `-y`, `--yes` | Answer yes to every question, for scripts and CI |
| `--system` | Install for all users under `/usr/local`, with sudo |
| `--prefix DIR` | Install under `DIR` |
| `--source DIR` | Build the checkout in `DIR` |
| `--ref REF` | Clone and build this branch or tag |
| `--uninstall` | Remove what the script installed |

`--uninstall` reads the list of installed files from
`~/.local/share/tron/install-manifest`, or `PREFIX/share/tron/install-manifest`
for other prefixes. Your configuration in `~/.config/tron` stays.

### zsh completions

With a user install, zsh completions go to `~/.local/share/zsh/site-functions`.
That directory is not on zsh's `fpath` by default, so add it in `~/.zshrc`
before `compinit`:

```zsh
fpath=(~/.local/share/zsh/site-functions $fpath)
```

## From a release archive

Each [release](https://github.com/skyline69/tron-terminal/releases) has
archives with a prebuilt binary for `x86_64-linux`, `aarch64-linux`,
`x86_64-macos` and `aarch64-macos`. Unpack one and run its install script. It
needs no Rust:

```sh
tar xzf tron-0.1.0-x86_64-linux.tar.gz
cd tron-0.1.0-x86_64-linux
./install.sh
```

The Linux archives are built on Ubuntu 24.04 and need glibc 2.39 or newer. On
older distributions, use the install script to build from source instead.

## Building by hand

tron needs Rust 1.98 or newer. At runtime it uses `tic` from ncurses to
install its terminfo entry.

On Linux, install the development files first:

```sh
# Fedora
sudo dnf install wayland-devel libxkbcommon-devel fontconfig-devel ncurses
# Debian / Ubuntu
sudo apt install libwayland-dev libxkbcommon-dev libfontconfig-dev ncurses-bin
# Arch
sudo pacman -S wayland libxkbcommon fontconfig ncurses
```

macOS needs only the Xcode command line tools.

```sh
cargo build --release
./target/release/tron
```

The desktop entry, icons and AppStream file are in `dist/` in the repository.

## Shell completions by hand

```sh
tron completions bash > ~/.local/share/bash-completion/completions/tron
tron completions zsh  > ~/.local/share/zsh/site-functions/_tron
tron completions fish > ~/.config/fish/completions/tron.fish
```
