# Pick a tmux shortcut for dividing a window into quarters with select-layout tiled

Not covered in the existing tips: `select-layout tiled` arranges every pane in a window into an equal grid. This is different from the even-horizontal and even-vertical presets, which only stack panes in one direction.

## The command

```
tmux select-layout tiled
```

tmux picks the row and column counts so the panes fill the window as evenly as possible. Four panes form a 2x2 grid, which is the quarter split. Five or six panes form a 3x2 grid, and so on.

## Explanation

The `tiled` preset ignores the current geometry and rebuilds the window from scratch. Any manual resizing you did is discarded. Use it when a window has accumulated splits and you want an even grid back without thinking about the layout.

The same preset is available from the prompt with `prefix` then `:` and `select-layout tiled`. Binding it to a key saves the trip through the prompt.

## Example

Bind it to `prefix` then `Q` in `~/.tmux.conf`:

```
bind-key Q select-layout tiled
```

Reload the config with `tmux source-file ~/.tmux.conf`. Now open a window, split it into four panes with `prefix` then `%` and `prefix` then `"`, drag the borders out of alignment, and press `prefix` then `Q`. All four panes snap back to a 2x2 grid.
