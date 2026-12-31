# Pick a tmux shortcut for dividing a window into quarters

Splitting a window into four equal panes takes several steps by hand. A single `tmux` command does it: a tiled layout that spreads panes evenly in a grid, with `select-layout tiled`.

## Command

```
select-layout tiled
```

Bind it to a key for one-press use:

```
bind-key Q select-layout tiled
```

Press `prefix` then `Q` to rearrange the current window into an even grid.

## Explanation

`tiled` is one of tmux's built-in layout presets. It arranges all panes in the window into a near-square grid of equal size. With four panes, you get a 2×2 grid, the quarters you want. With five or six, it fills the grid as evenly as it can.

Unlike splitting manually, `tiled` does not care how the panes were created. Run it after a series of splits, joins, or breaks, and tmux recalculates every pane's size from scratch.

Because it is a layout preset, you can also cycle through it with `next-layout` (`prefix` then `Space`) without binding a new key.

## Example

Create four panes in one window by splitting, then tile them:

```
tmux new-session -d -s grid
tmux split-window -t grid
tmux split-window -t grid
tmux split-window -t grid
tmux select-layout -t grid tiled
tmux attach -t grid
```

The four panes now sit in a 2×2 grid of equal size. The result is the same whatever sizes the splits produced before.
