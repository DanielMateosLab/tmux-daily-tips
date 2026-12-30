# Pick a tmux shortcut for dividing a window into quarters without leaving the keyboard

Splitting a window into four equal panes usually takes several splits and resizes. tmux's `select-layout tiled` arranges any number of panes into an even grid in one keystroke, so you can split freely and then snap everything into a balanced quarter-grid.

## Command

```
tmux select-layout tiled
```

Bind it to a key in your config so it works from the prefix:

```
bind T select-layout tiled
```

## Why it helps

- You do not need to plan split sizes ahead of time. Split as many times as you like, then press `prefix T`.
- With four panes, `tiled` produces a 2x2 grid of equal quarters.
- It keeps working as panes are added or removed, so the grid rebalances automatically.

## Example

Start with one pane and build a 2x2 grid:

1. Press `prefix %` to split vertically, then `prefix "` to split the left and right halves horizontally.
2. Press `prefix Space` or run `tmux select-layout tiled` to even out the four panes into quarters.

With the binding above, step 2 becomes a single `prefix T`.

To apply the grid from a script, target a specific window:

```
tmux select-layout -t mysession:1 tiled
```
