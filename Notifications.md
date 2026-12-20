# Notifications

Programs can show desktop notifications through tron with three escape
sequences:

| Sequence | Origin |
|---|---|
| `OSC 9 ; body ST` | iTerm2 and ConEmu |
| `OSC 777 ; notify ; title ; body ST` | urxvt, used by many tools |
| `OSC 99 ; ... ST` | kitty's notification protocol |

## Try it

```sh
printf '\e]777;notify;Build;finished\e\\'
printf '\e]9;Tests passed\e\\'
```

By default a notification shows only while the tron window has no focus.

## Settings

```toml
[notifications]
# never, unfocused (only while the window has no focus) or always.
mode = "unfocused"
# Run as: command --app-name tron -- title body.
# Default: notify-send, or osascript on macOS.
command = "notify-send"
```

On Linux, tron runs `notify-send`, from `libnotify` (Fedora) or `libnotify-bin`
(Debian and Ubuntu). On macOS, when running from `tron.app` with the default
`command = "osascript"`, tron posts native `UNUserNotificationCenter` banners
and focuses the originating window when you click a banner. Bare binaries run
outside an app bundle fall back to `osascript`.

## Notify when a long command finishes

With a notification after long commands, you can switch away while a build
runs.

**fish** (`~/.config/fish/config.fish`):

```fish
function __notify_long_command --on-event fish_postexec
    if test $CMD_DURATION -gt 10000
        printf '\e]777;notify;%s;finished in %ss\e\\' (string split ' ' -- $argv)[1] (math -s0 $CMD_DURATION / 1000)
    end
end
```

**zsh** (`~/.zshrc`):

```zsh
preexec() { _cmd_start=$SECONDS; _cmd_name=${1%% *} }
precmd() {
    if (( ${_cmd_start:-$SECONDS} + 10 < SECONDS )); then
        printf '\e]777;notify;%s;finished\e\\' "$_cmd_name"
    fi
    unset _cmd_start
}
```

If you also use the prompt marks from [[Shell Integration]], put both into the
same `precmd` and `preexec` functions.

## Coding agent notifications

For recognized coding agent harnesses (including harnesses run inside `tmux` or
over `ssh` remote commands), tron sends deduplicated notifications when:

- The agent emits an explicit notification (`OSC 9`, `99`, or `777`), finishes
  progress reporting (`OSC 9;4`), or rings the bell while unfocused.
- Working output goes quiet for `idle_seconds` (default `4`, toggle with
  `idle_notify = false`).
- The harness process group exits while the window is unfocused (switching
  panes or detaching `tmux` does not trigger an exit notice).

Turn notifications off globally with `notify = false` under `[harness]`, or
per agent under `[harness.notify_on]` (for example `agy = false`). All
harness notifications respect `[notifications].mode`.

## The bell

A bell (`\a`) from a program is separate from notifications:

```toml
[bell]
# none, visual (flash), attention (urgency hint while unfocused) or both.
mode = "attention"
```
