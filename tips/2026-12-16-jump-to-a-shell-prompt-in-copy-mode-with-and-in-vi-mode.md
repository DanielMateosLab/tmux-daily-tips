# Jump to a shell prompt in copy mode with `{` and `}` in vi mode

Copy mode in vi keys already moves between words and lines. Its `{` and `}` keys move the cursor to the previous and next blank line, which makes them useful for jumping between paragraphs of command output.

With `mode-keys` set to `vi`, enter copy mode with `prefix` then `[`, then press `{` to move up to the nearest blank line above and `}` to move down to the nearest blank line below.

Add this to `~/.tmux.conf` so vi keys are active:

```
set-window-option -g mode-keys vi
```

Then reload the config:

```
tmux source-file ~/.tmux.conf
```

Example: a long `git log` output has a blank line between each commit. Press `prefix` `[`, then `{` repeatedly to jump between commits without scrolling line by line. Press `q` to leave copy mode.
