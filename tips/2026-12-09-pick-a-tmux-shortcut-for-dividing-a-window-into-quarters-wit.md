# Pick a tmux shortcut for dividing a window into quarters with select-layout tiled

The `select-layout tiled` command arranges every pane in a window into an even grid, so four panes sit in a 2×2 square. Bind it to a key so one press turns a messy window into a tidy grid.

## Command

```
tmux select-layout tiled
```

Inside tmux, the default binding is `prefix` followed by `M-6` (Alt-6) on many builds, but the reliable way is to bind your own key. Add this to `~/.tmux.conf`:

```
bind-key T select-layout tiled
```

Then reload with `tmux source-file ~/.tmux.conf`, or use `prefix` then `:` and type the same command.

## Why it helps

`tiled` ignores the current split history and rebuilds the window from scratch. It is useful after you have created several splits by hand and the pane sizes have drifted apart. Unlike `select-layout even-horizontal` or `even-vertical`, which put all panes in one row or column, `tiled` spreads them in a grid. Four panes become two rows of two, five panes become a 3-and-2 arrangement, and so on.

## Example

Start with a window that has four panes of wildly different sizes after a few resizes and splits. Press `prefix` then `T`. All four panes snap into equal quarters in one step.

To check which layout you ended up with, run:

```
tmux display-message -p '#{window_layout}'
```

Each pane in the grid keeps its contents. Only the geometry changes, so running programs keep running.
