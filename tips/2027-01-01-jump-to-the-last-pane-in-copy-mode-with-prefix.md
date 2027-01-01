# Jump to the last pane in copy mode with `prefix` + `-`

Copy mode is useful for reading history, but navigating to the right spot with the arrow keys is slow. In vi-style copy mode, the `-` key is not bound by default, so it's worth knowing which keys actually move you around quickly.

## The shortcut

`prefix` then `[` enters copy mode. Inside it, with vi keys enabled:

- `H` / `M` / `L` jump to the top, middle, and bottom of the visible screen
- `g` / `G` jump to the top and bottom of the full history
- `{` / `}` jump to the previous or next blank line, which is the fastest way to move between command outputs

## Why it helps

Shell output usually separates commands with blank lines or prompts. Hopping by paragraph with `{` and `}` lets you skim past a long `ls` or `git log` to find the output you want, without counting lines or holding a key down.

## Example

Suppose a long build ran and you want the error near the top of its output:

```
prefix [         # enter copy mode
g                # jump to the oldest line in history
}                # step forward to the next blank line
/error           # search for "error" (then n / N to repeat)
```

Press `q` to exit copy mode and return to the live prompt.

Note that `{` and `}` require `mode-keys vi` in your config (`set -g mode-keys vi`). Without it, copy mode uses emacs bindings, where paragraph movement is `M-{` and `M-}`.
