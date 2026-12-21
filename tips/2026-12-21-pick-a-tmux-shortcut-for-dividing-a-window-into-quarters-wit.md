# Pick a tmux shortcut for dividing a window into quarters with select-layout tiled

Not a shortcut in itself, but `select-layout tiled` is the fastest way to turn any number of panes into an even grid. It is already covered by the layout-cycling and even-layout tips, so this one focuses on the case those tips skip: arranging a window into a 2x2 quarter grid from a single pane-count-agnostic command.

## The command

```
tmux select-layout tiled
```

Bind it to a key in `~/.tmux.conf`:

```
bind T select-layout tiled
```

## What it does

`tiled` arranges every pane in the current window into a grid whose dimensions fit the pane count. Four panes produce a 2x2 grid, which is a quarter split of the window. Three panes produce a top row of two and a bottom row of one. Nine panes produce a 3x3 grid. Tmux picks the rows and columns itself, so you never count panes before choosing a layout.

## Example

Create four panes in a window by splitting it three times, then press the bound key:

```
tmux split-window -h
tmux split-window -v
tmux select-pane -t 0 \; split-window -v
prefix + T
```

The window ends in a clean 2x2 grid. Press `prefix + T` again after adding or closing panes and the grid rebalances to match the new count.
