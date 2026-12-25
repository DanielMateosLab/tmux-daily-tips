# Pick a tmux shortcut for dividing a window into quarters with select-layout tiled

Running `select-layout tiled` arranges every pane in a window into an evenly spaced grid. With four panes you get a 2×2 quadrant layout, and tmux sizes each cell to match. The layout name can be typed by hand or bound to a key.

## The command

```
select-layout tiled
```

The `tiled` preset places panes in as near-square a grid as the pane count allows. Three panes give two on top and one spanning the bottom, four panes give a 2×2 grid, and so on. Calling it again on the same window keeps the grid stable, so you can rearrange freely and snap back at any time.

## Bind it to a key

Add this to `~/.tmux.conf` to map the prefix followed by `Q` to the tiled layout:

```
bind Q select-layout tiled
```

Reload the config with `tmux source-file ~/.tmux.conf`, then press `prefix` + `Q` whenever the panes drift out of shape.

## Example

Start with four panes split at odd sizes. Press `prefix` + `Q` and every pane snaps to an equal quadrant. The same keystroke works in any window, so you never have to remember which split went where.
