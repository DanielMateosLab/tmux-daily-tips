# Pick a tmux shortcut for dividing a window into quarters with select-layout tiled

Run `select-layout tiled` to arrange every pane in a window into an even grid. The `tiled` preset places panes as close to a square grid as the pane count allows. It is the fastest way to turn four panes into quarters without resizing each one by hand.

The preset is in the `select-layout` cycle, but it is easy to miss when you cycle with `Prefix + Space`. Binding it to a key lets you jump straight to the grid.

## Bind it to a key

Add this to `~/.tmux.conf`:

```tmux
bind T select-layout tiled
```

Reload the config with `Prefix + r` (if you have bound `source-file`), or run `tmux source-file ~/.tmux.conf`.

## Example

Split a window into four panes, then press `Prefix + T`:

1. Start with `Prefix + %` and `Prefix + "` to create uneven splits.
2. Press `Prefix + T`. All four panes snap into a 2×2 grid of equal quarters.
3. Press `Prefix + T` again after adding a fifth pane. tmux rebalances the grid to fit five panes.

`tiled` assigns rows and columns automatically, so you never need to count them. With an odd pane count, the last row holds fewer panes.
