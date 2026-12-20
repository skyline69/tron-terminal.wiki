# Configuration

tron reads `~/.config/tron/config.toml`. On macOS it uses the same path,
not `~/Library`. The first launch writes a fully commented example there, and
every key is optional: remove a key to get its default.

```
~/.config/tron/
  config.toml           configuration
  themes/<name>.toml    color themes (see [[Themes]])
  shaders/<name>.wgsl   post-processing shaders (see [[Shaders]])
```

- **Hot reload.** tron watches this directory and applies changes to open windows as you save. `Ctrl+Shift+,` (`Cmd+,` on macOS) reloads by hand.
- **Errors.** A mistake, such as an unknown key or a wrong value, is shown in the window for 15 seconds and logged. tron then runs with the valid parts.
- **Other directories.** `tron --config-dir DIR` or the environment variable `TRON_CONFIG_DIR` point tron at another configuration directory.
- **Startup screen.** The Settings, Themes, Shaders and Agents tabs of `tron --startup` edit this file for you, with a live preview.

## Top level

```toml
# Startup screen before the shell. Unset: only on the first launch.
startup = true
# Animate the startup screen. false for reduced motion.
startup_animations = true
# A built-in theme or themes/<name>.toml.
theme = "tron"
# Follow OS light/dark appearance automatically (each falls back to `theme`).
# theme_light = "tron-light"
# theme_dark = "tron"
```

## `[font]`

```toml
[font]
family = "monospace"
size = 12.0
fallback = ["Symbols Nerd Font Mono", "Noto Color Emoji"]
features = ["ss01", "zero"]
ligatures = true
bold_family = "Iosevka Heavy"
italic_family = "Victor Mono"
bold_italic_family = "Victor Mono"
variations = { wght = 450, wdth = 90 }
hinting = "auto"
bidi = true
```

| Key | Default | Meaning |
|---|---|---|
| `family` | `"monospace"` | Font family, found through fontconfig on Linux and Core Text on macOS |
| `size` | `12.0` | Size in points |
| `fallback` | `[]` | Families tried in order before the system fallback |
| `features` | `[]` | OpenType features, for example `"ss01"` or `"zero"` |
| `ligatures` | `true` | Programming ligatures. `false` disables `calt`, `liga` and `dlig` |
| `bold_family`, `italic_family`, `bold_italic_family` | `family` | Separate families for styled text |
| `variations` | none | Variable font axes, such as `wght` and `wdth` |
| `hinting` | `"auto"` | Outline hinting: `auto` (on below 1.5x display scale), `on` or `off` |
| `bidi` | `true` | Reorder rows with right-to-left text (Arabic, Hebrew) for display |
| `adjust_cell_width` | `1.0` | Multiplier on cell width (`0.5` to `2.0`) |
| `adjust_cell_height` | `1.0` | Multiplier on cell height (`0.5` to `3.0`); keeps the baseline centered |

Box drawing, block elements, Braille patterns and Powerline glyphs are drawn
by tron to fit every cell exactly, whatever the font.

## `[window]`

| Key | Default | Meaning |
|---|---|---|
| `title` | `"tron"` | Window title, until a program sets one |
| `padding_x`, `padding_y` | `10`, `8` | Space around the text, in logical pixels |
| `center_grid` | `true` | Split remainder pixels evenly across opposite edges around the cell grid |
| `opacity` | `1.0` | Background opacity from `0.0` to `1.0` |
| `unfocused_opacity` | `1.0` | Background opacity while unfocused (`0.1` to `1.0`) |
| `unfocused_dim` | `0.0` | Dim content toward the background while unfocused (`0.0` to `0.8`) |
| `blur` | `false` | Blur what is behind a translucent window on macOS (`NSVisualEffectView`) and supporting Wayland compositors (KDE Plasma) |
| `blur_material` | `"fullscreen-ui"` | macOS blur material when `blur = true`: `fullscreen-ui`, `hud-window`, `menu`, `popover`, `sidebar`, `selection`, `titlebar`, `header-view`, `tooltip` or `under-window-background` |
| `decorations` | `true` | Window title bar and borders |
| `columns`, `rows` | `100`, `30` | Initial window size in cells |
| `close_on_exit` | `true` | Close the window when the shell exits. `false` keeps it open until a key press |
| `option_as_alt` | `"none"` | macOS: Option keys that act as Alt: `none`, `left`, `right` or `both` |
| `secure_input_indicator` | `true` | Show an animated emerald top-edge bar, emerald cursor and padlock card while a program turns off echo for a password prompt |
| `background_image` | none | Path to a PNG or JPEG image drawn behind terminal cells (before post-shaders). Files in `~/.config/tron/backgrounds/` appear in `tron settings` |
| `background_image_opacity` | `0.35` | Opacity of the background image from `0.0` to `1.0` |
| `background_image_fit` | `"cover"` | How the background image fills the window: `cover`, `contain` or `stretch` |

## `[cursor]`

| Key | Default | Meaning |
|---|---|---|
| `shape` | `"block"` | `block`, `beam` or `underline` |
| `blinking` | `"app"` | `app` blinks when the application asks for it; `always` or `never` override that |
| `blink_interval_ms` | `530` | Blink interval |
| `smooth` | `true` | Glide the cursor smoothly between cells while snapping on scrolls, `tmux` scroll regions, prompt redraws, and submit/reset keys |
| `smooth_ms` | `70` | Duration of smooth cursor glides in milliseconds (`0` snaps immediately) |
| `fade_blink` | `true` | Ease cursor opacity smoothly while blinking instead of snapping on and off |
| `beam_width` | unset | Beam cursor width in logical pixels (minimum `1`). Unset uses font stroke width |
| `underline_height` | unset | Underline cursor height in logical pixels (minimum `1`). Unset uses twice font stroke width |

## `[colors]`

Overrides single colors of the selected theme. The keys are the same as in a
theme file; see [[Themes]].

```toml
[colors]
foreground = "#c7d5e0"
background = "#0a0e14"
cursor = "#4fd6ff"
cursor_text = "#0a0e14"
selection_background = "#1f4a6b"
selection_foreground = "#ffffff"
normal = ["#1b2230", "#ff5c75", "#5ce6a6", "#ffc86b", "#4f9dff", "#c38bff", "#4fd6ff", "#c7d5e0"]
bright = ["#4a5568", "#ff8095", "#86f0bf", "#ffd99a", "#7fb8ff", "#d6adff", "#8ae6ff", "#eef4f8"]
# Draw bold text in ANSI colors 0-7 with the bright variant.
bold_is_bright = false
# Minimum WCAG contrast ratio between foreground and background (1.0 disables, up to 21.0).
minimum_contrast = 1.0
```

## `[scrollback]`

| Key | Default | Meaning |
|---|---|---|
| `lines` | `10000` | Lines kept in history |
| `multiplier` | `3.0` | Lines per mouse wheel step |
| `exit_marks` | `true` | Draw a green or red tick in the left margin for completed `OSC 133;D;<code>` commands |
| `command_dividers` | `false` | Draw a faint horizontal divider above each `OSC 133` prompt line after command output |
| `command_highlight` | `true` | Tint the `OSC 133` command block containing the active selection |

## `[shell]`

| Key | Default | Meaning |
|---|---|---|
| `program` | `$SHELL`, then `/bin/sh` | Program to run |
| `args` | `[]` | Its arguments, for example `["--login"]` |
| `term` | `"xterm-tron"` | Value of `TERM`. `"xterm-256color"` suits systems without the tron terminfo entry; see [[Remote Hosts]] |
| `env` | `{}` | Extra environment variables, for example `{ EDITOR = "nvim" }` |

On macOS, the default shell starts as a login shell, like in Terminal.app.

## `[selection]`

| Key | Default | Meaning |
|---|---|---|
| `word_separators` | ``",│`\|:\"'()[]{}<>"`` | Characters that end a word for double click |
| `copy_on_select` | `true` | Copy selections to the primary selection, for middle click paste |

## `[clipboard]`

| Key | Default | Meaning |
|---|---|---|
| `osc52` | `"copy"` | Clipboard access for applications through OSC 52: `disabled`, `copy` or `copy-paste` |

`copy` lets programs, such as vim or tmux over ssh, set the clipboard.
`copy-paste` also lets them read it; allow that only for programs you trust.

## `[shader]`

| Key | Default | Meaning |
|---|---|---|
| `files` | `[]` | WGSL shaders applied in order; built-in names or files in `shaders/` |
| `animation` | `"auto"` | `auto`, `always` or `never`; see [[Shaders]] |
| `fps` | `0` | Frame rate cap of continuous shader animations, such as `30` to save power; `0` follows the display |

## `[images]`

| Key | Default | Meaning |
|---|---|---|
| `memory_limit` | `320` | Memory for decoded kitty graphics protocol images, in MiB |
| `file_transfer` | `true` | Let applications send images as file paths |

## `[bell]`

| Key | Default | Meaning |
|---|---|---|
| `mode` | `"attention"` | `none`, `visual` (flash), `attention` (urgency hint while unfocused) or `both` |

## `[links]`

| Key | Default | Meaning |
|---|---|---|
| `open_command` | `xdg-open`, `open` on macOS | Program that opens links clicked with Ctrl (Cmd on macOS) |

## `[notifications]`

| Key | Default | Meaning |
|---|---|---|
| `mode` | `"unfocused"` | Desktop notifications from applications: `never`, `unfocused` or `always` |
| `command` | `notify-send`, `osascript` on macOS | Command run as `command --app-name tron -- title body`. On macOS, default `osascript` uses native `UNUserNotificationCenter` banners inside `tron.app` (with click-to-focus) and falls back to `osascript` outside a bundle |

See [[Notifications]].

## `[updates]`

| Key | Default | Meaning |
|---|---|---|
| `check` | `true` | Look on GitHub for a newer tron at most once a day and show a notice in the window when one is out |

See [[Getting Started#updates]].

## `[harness]`

| Key | Default | Meaning |
|---|---|---|
| `line` | `true` | Sweep a glowing line across the top edge when a coding agent harness starts |
| `fade_in` | `false` | Fade in new text written by the harness (typed text and screenfuls show at once) |
| `fade_in_ms` | `150` | Duration of the fade-in in milliseconds when `fade_in` is `true` (`0` shows at once) |
| `notify` | `true` | Send desktop notifications for harness turns, progress completion, unfocused bells, and exits |
| `idle_notify` | `true` | Notify when a harness turn goes idle after working output |
| `idle_seconds` | `4` | Quiet seconds required before an idle turn notification fires (minimum `1`) |
| `notify_on` | `{}` | Optional per-harness notification overrides, such as `claude = false` |
| `colors` | `{}` | Line colors by command name, such as `claude = "#d97757"`. Overrides the brand colors and adds other harnesses |
| `themes` | `{}` | Theme overrides by command name, applied while that harness runs |
| `shaders` | `{}` | Shader chain overrides by command name, applied while that harness runs |

See [[Getting Started#coding-agents]]. Run `tron agents` to pick per-agent
themes and shaders with a live preview.

## `[keybindings]`

See [[Key Bindings]].

## A complete example

```toml
theme = "catppuccin-mocha"

[font]
family = "JetBrains Mono"
size = 11.5
features = ["zero"]

[window]
opacity = 0.92
blur = true
padding_x = 14
padding_y = 12

[cursor]
shape = "beam"
blinking = "never"

[scrollback]
lines = 50000

[shader]
files = ["starfield-dark.wgsl", "cursor-tail.wgsl"]

[keybindings]
"ctrl+shift+k" = "clear_scrollback"
"ctrl+shift+o" = "copy_command_output"
```
