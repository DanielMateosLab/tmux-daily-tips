# Pick a tmux shortcut for dividing a window into quarters: `select-layout tiled`

Not yet covered in the existing tips: `select-layout tiled` arranges every pane in a window into an even grid. The grid adapts to the pane count, so four panes form a 2×2 block and six panes form a 3×2 block.

Earlier tips cover cycling layouts, `even-horizontal` and `even-vertical` presets, and pane-by-pane sizing. The `tiled` preset fills a grid in one keystroke, which the others do not.

## Command

```
tmux select-layout tiled
```

Inside tmux, bind it to a key in `~/.tmux.conf` so it works with the prefix:

```
bind T select-layout tiled
```

## Example

Start with a window holding four panes, one of them tall and narrow after a series of splits. Press the prefix followed by `T`, and the four panes snap into a 2×2 grid of equal cells.

From the shell, the same effect comes from a script that runs after spawning several panes:

```
tmux split-window -h
tmux split-window -v
tmux split-window -v
tmux select-layout tiled
```

Each `split-window` adds a pane, and the final `select-layout tiled` rearranges all of them into a grid. Use it after batch-spawning panes, since manual splits often leave uneven sizes.

`tiled` is a preset, so tmux recalculates the grid on every call. Any manual resize you made is discarded, which makes it a reset rather than an adjustment.
