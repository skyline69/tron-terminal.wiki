# Development

## Building

See [[Installation]] for the dependencies. Then:

```sh
git clone https://github.com/skyline69/tron-terminal.git
cd tron-terminal
cargo build --release
./target/release/tron
```

Development builds optimize dependencies, so `cargo run` stays usable for
testing.

## Checks

These run in CI on Linux and macOS:

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo nextest run --workspace
shellcheck install.sh
```

Tests use [cargo-nextest](https://nexte.st): `cargo install cargo-nextest`.

## Architecture

| Crate | Purpose |
|---|---|
| `tron-core` | Parser, grid, scrollback, reflow, selection, search, images and terminal state. No GPU or window code |
| `tron-font` | Font discovery and fallback, shaping, rasterization and generated box drawing glyphs |
| `tron-render` | wgpu renderer: instanced cells, glyph atlases, images and post-processing shaders |
| `tron-pty` | Pseudo terminal and child process |
| `tron-config` | Configuration, themes, key bindings, built-in themes and shaders, hot reload |
| `tron-startup` | The startup screen, a ratatui program run inside the terminal |
| `tron` | The application: windows, input, clipboard, terminfo, accessibility |

The pty reader thread parses output into `tron-core` under a lock. For each
frame, the event loop takes a snapshot of the changed rows and renders from
it, so parsing never waits for drawing.

## Headless benchmark

```sh
cargo run --release -p tron-core --example throughput [plain|sgr|unicode] [repeat]
```

For steadier numbers than wall time, use `perf stat -e cycles`.

## Adding a built-in theme or shader

- **Themes:** add `examples/themes/<name>.toml`. The build embeds every file in that directory.
- **Shaders:** add `examples/shaders/<name>.wgsl`. Record the author and license in three places: the file header, `crates/tron-startup/src/credits.toml` and the table in `examples/shaders/README.md`.

## Releasing

1. Bump `version` under `[workspace.package]` in `Cargo.toml` and commit.
2. Push to the `release` branch: `git push origin main:release`.

The release workflow then builds these packages:

| Package | Built by |
|---|---|
| `tron-VERSION-ARCH-linux.tar.gz` | An AlmaLinux 9 container (glibc 2.34) on x86_64 and aarch64 runners |
| `tron-VERSION-ARCH.AppImage` | `appimagetool` from the same binaries, with zsync update information |
| `tron-VERSION-ARCH.flatpak` | `flatpak-builder` from `dist/flatpak/dev.tron.Terminal.yml` |
| `tron-VERSION-ARCH-macos.tar.gz` | macOS runners, for aarch64 and x86_64 |
| `tron-VERSION-macos.dmg` | A universal `tron.app` (`lipo`), packed by `dmgbuild` with `dist/macos/dmg-settings.py` and the background from `dist/macos/background.svg` |

Finally it generates release notes and `CHANGELOG.md` with
[git-cliff](https://git-cliff.org) from `cliff.toml`, writes `SHA256SUMS`, tags
`vX.Y.Z` and publishes the GitHub release.

To test packaging changes without releasing, run the workflow by hand with
`publish` turned off:

```sh
gh workflow run release.yml -f publish=false
```

The packages then appear as workflow artifacts.

After changing `dist/macos/background.svg` or the app icon, render the PNGs
again:

```sh
magick -background none -density 96 dist/macos/background.svg -resize 660x400 -depth 8 dist/macos/background.png
magick -background none -density 192 dist/macos/background.svg -resize 1320x800 -depth 8 dist/macos/background@2x.png
magick -background none -density 1536 dist/dev.tron.Terminal.svg -resize 1024x1024 -depth 8 dist/macos/icon-1024.png
```

A version that is already tagged is skipped. Commit subjects are plain
sentences ("Fix the crash when tron exits"); `cliff.toml` groups them into
features, fixes, performance and other changes by their first word.

## License

tron is licensed under MIT OR Apache-2.0. Built-in shaders ported from other
authors keep their own licenses; see
[`examples/shaders/README.md`](https://github.com/skyline69/tron-terminal/blob/main/examples/shaders/README.md).
