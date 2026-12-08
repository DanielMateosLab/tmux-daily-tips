# Pick a tmux shortcut for dividing a window into quarters with select-layout tiled

Running `select-layout tiled` arranges every pane in a window into an even grid, but it only handles the grid shape tmux picks. Bind a key to it and you get a quick way to reset a crowded window to an equal-sized grid without cycling through presets.

The command is `select-layout tiled`, and it has no default key binding in tmux. Add one to `~/.tmux.conf`:

```
bind T select-layout tiled
```

Then reload the config with `prefix` + `:` and `source-file ~/.tmux.conf`, or restart tmux.

After that, press `prefix` + `T` in any window and tmux rearranges all of its panes into an equal grid. With four panes, you get a 2×2 layout, which is the quarter split the name suggests. With six panes, you get a 3×2 grid, and tmux keeps the rows and columns as even as the pane count allows.

Example: you start with three panes stacked unevenly after a series of splits. Press `prefix` + `T` and the window becomes an even grid with each pane taking roughly the same width and height. Press `prefix` + `T` again and nothing changes, because the layout is already tiled.

`tiled` differs from `even-horizontal` and `even-vertical`, which put all panes in one row or one column. Use `tiled` when you want panes in both directions at once.
