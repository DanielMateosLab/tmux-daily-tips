# Pick a tmux shortcut for dividing a window into quarters with select-layout tiled

The `select-layout tiled` command arranges every pane in a window into an even grid, so four panes form a 2×2 square. It is the fastest way to give a set of panes equal space without resizing each one by hand.

Bind it to a key so you can reach it without typing the command:

```tmux
bind T select-layout tiled
```

Put that line in `~/.tmux.conf`, then run `tmux source-file ~/.tmux.conf` or press `prefix` + `:` and type `source-file ~/.tmux.conf`. Now `prefix` + `T` retiles the current window.

The tiled layout places panes in rows and columns as evenly as the pane count allows. Three panes produce two on top and one spanning the bottom. Four panes produce a clean 2×2 grid. Adding or closing a pane does not retile automatically, so press `prefix` + `T` again after changing the pane count.

Example: open four panes with `prefix` + `"` and `prefix` + `%` in alternating splits, then press `prefix` + `T`. The four panes snap into a 2×2 grid of equal size.
