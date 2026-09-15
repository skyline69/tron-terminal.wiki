# Key Bindings

Bindings live under `[keybindings]` in `~/.config/tron/config.toml`. Each entry
maps a key combination to an action. Your entries override the defaults, and
the action `none` removes a default.

```toml
[keybindings]
"ctrl+shift+c" = "none"                 # remove a default
"alt+enter" = "new_window"
"ctrl+shift+k" = "clear_scrollback"
"ctrl+shift+o" = "copy_command_output"
"super+u" = "text:"               # send Ctrl+U to the application
```

Changes apply while tron runs. An invalid combination or unknown action is
reported in the window.

## Default bindings

| Linux | macOS | Action |
|---|---|---|
| `ctrl+shift+c` | `super+c` | `copy` |
| `ctrl+shift+v` | `super+v` | `paste` |
| `shift+insert` | `shift+insert` | `paste_selection` |
| `ctrl+equal`, `ctrl+plus` | `super+equal`, `super+plus` | `increase_font_size` |
| `ctrl+minus` | `super+minus` | `decrease_font_size` |
| `ctrl+0` | `super+0` | `reset_font_size` |
| `shift+page_up` | `shift+page_up`, `super+page_up` | `scroll_page_up` |
| `shift+page_down` | `shift+page_down`, `super+page_down` | `scroll_page_down` |
| `shift+home` | `super+home` | `scroll_to_top` |
| `shift+end` | `super+end` | `scroll_to_bottom` |
| | `super+k` | `clear_scrollback` |
| `ctrl+shift+f` | `super+f` | `search` |
| `ctrl+shift+p` | `super+shift+p` | `command_palette` |
| `ctrl+shift+z` | `super+up` | `scroll_to_previous_prompt` |
| `ctrl+shift+x` | `super+down` | `scroll_to_next_prompt` |
| `ctrl+shift+g` | `super+shift+up` | `select_command_output` |
| `ctrl+shift+n` | `super+n` | `new_window` |
| `ctrl+shift+comma` | `super+comma` | `reload_config` |

## Actions

| Action | Effect |
|---|---|
| `copy` | Copy the selection to the clipboard |
| `paste` | Paste the clipboard |
| `paste_selection` | Paste the primary selection |
| `increase_font_size`, `decrease_font_size`, `reset_font_size` | Change the font size |
| `scroll_line_up`, `scroll_line_down` | Scroll one line |
| `scroll_page_up`, `scroll_page_down` | Scroll one page |
| `scroll_to_top`, `scroll_to_bottom` | Scroll to the oldest line or back to the prompt |
| `clear_scrollback` | Delete the scrollback |
| `scroll_to_previous_prompt`, `scroll_to_next_prompt` | Jump between shell prompts (needs [[Shell Integration]]) |
| `select_command_output` | Select the output of the last command, or of the command at the top of the view |
| `copy_command_output` | Copy that output to the clipboard |
| `search` | Open the Find box |
| `command_palette` | Open the command palette, which lists every command to type and run |
| `new_window` | Open a new window in the current directory |
| `reload_config` | Reload `config.toml` |
| `text:...` | Send the text after `text:` to the application |
| `none` | Remove the binding |

## Key syntax

A combination is modifiers and one key, joined with `+`. Case does not matter.

**Modifiers:** `ctrl` (or `control`), `shift`, `alt` (or `option`), `super`
(or `cmd`, `meta`, `logo`).

**Keys:**

- Any single character: `a`, `1`, `/`, `;`
- Names for characters: `plus`, `minus`, `equal`, `comma`, `period` (`dot`), `slash`, `backslash`, `space`
- Named keys: `enter` (`return`), `tab`, `backspace`, `escape` (`esc`), `insert` (`ins`), `delete` (`del`), `home`, `end`, `page_up` (`pageup`, `pgup`), `page_down` (`pagedown`, `pgdn`), `up`, `down`, `left`, `right`
- Function keys `f1` to `f35`

`ctrl++` binds the plus key itself.

## Sending text

`text:` sends any string, which is useful for control characters and escape
sequences. TOML escapes such as `` (Ctrl+U) and `` (Escape) work in
the value:

```toml
[keybindings]
"super+backspace" = "text:"       # delete to line start in most shells
"alt+left" = "text:b"             # word left in readline
```

## macOS: Option as Alt

By default the Option keys type special characters. Set `option_as_alt` under
`[window]` to `left`, `right` or `both` to make them act as Alt.
