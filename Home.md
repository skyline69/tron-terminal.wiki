<p align="center">
  <img src="https://raw.githubusercontent.com/skyline69/tron-terminal/main/dist/dev.tron.Terminal.svg" alt="tron icon" width="96" height="96">
</p>

# tron

tron is a GPU accelerated terminal emulator for Linux and macOS, written in
Rust. It puts speed first: it launches in about 55 ms and outpaces Alacritty
and Ghostty in throughput benchmarks. Then it makes the terminal yours with
WGSL shaders, hundreds of themes and hot reloaded configuration.

## Start here

- **[[Installation]]:** install, upgrade and uninstall on Linux and macOS, also with Homebrew.
- **[[Getting Started]]:** the startup screen, everyday keys, search and selection.
- **[[Configuration]]:** every setting in `config.toml`.

## Make it yours

- **[[Themes]]:** built-in themes and writing your own.
- **[[Shaders]]:** turning on post-processing and cursor effects, and the built-in list.
- **[[Writing Shaders]]:** the WGSL shader API, examples and porting from Ghostty or Shadertoy.
- **[[Key Bindings]]:** default keys, key syntax and actions.

## Features in depth

- **[[Shell Integration]]:** prompt marks, jumping between prompts and selecting command output.
- **[[Images and Graphics]]:** kitty graphics, Sixel, iTerm2 images and video.
- **[[Remote Hosts]]:** the `xterm-tron` terminfo entry over ssh, docker and sudo.
- **[[Notifications]]:** desktop notifications from applications.

## Reference

- **[[Environment Variables]]**
- **[[Troubleshooting]]**
- **[[Performance]]**
- **[[Development]]:** building, architecture and releasing.

Linux (Wayland and X11) and macOS are supported. Tabs and splits are out of
scope: use your window manager or a multiplexer.
