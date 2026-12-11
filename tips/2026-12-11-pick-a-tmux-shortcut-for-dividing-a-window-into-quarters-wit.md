# Pick a tmux shortcut for dividing a window into quarters with select-layout tiled

Lay out four panes in a 2x2 grid with one command: `select-layout tiled`. Tmux arranges every pane in the window into an evenly sized grid, so you skip manual splitting and resizing when you need four equal panes at once.

## Command

```
tmux select-layout tiled
```

Bind it to a key in `~/.tmux.conf` so the grid is one keystroke away:

```
bind T select-layout tiled
```

With that binding in place, press `prefix` then `T` to reflow the window into a grid.

## How it works

The `tiled` preset divides the window area into as many equal cells as there are panes. With four panes, tmux produces a 2x2 grid. With three panes, it produces two cells on top and one spanning the bottom row. Tmux recalculates the grid each time you run the command, so adding or closing panes and then re-running it keeps the layout even.

Tiled layout ignores the pane order you built up with splits. Each pane lands in a cell based on its index, so run `prefix` then `q` first if you need to confirm which number belongs to which pane.

## Example

Create a window with four shells, each in a different directory, then tile them:

```
tmux new-window -n dev
tmux split-window -h
tmux split-window -v
tmux select-pane -t 0
tmux split-window -v
tmux select-layout tiled
```

The four panes end up in equal quadrants. Press `prefix` then `T` at any point to snap the window back to an even grid after resizing.
