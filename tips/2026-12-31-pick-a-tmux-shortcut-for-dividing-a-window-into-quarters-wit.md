# Pick a tmux shortcut for dividing a window into quarters with `select-layout tiled`

Splitting a window into four equal panes by hand takes several split-and-resize steps. tmux can do it in one command using the `tiled` layout preset, which arranges every pane in a grid of roughly equal size.

## The command

```
tmux select-layout tiled
```

Inside a tmux session, bind it to a key so you can reach it with the prefix:

```
bind-key T select-layout tiled
```

Press `prefix` then `T` to rearrange the current window into a grid.

## How it works

`tiled` takes the panes in the current window and places them into the most square grid that fits their count. Two panes sit side by side, three form a row of two with one below, and four form a 2x2 grid. Each pane gets an equal share of the window, so four panes give you quarters.

Because the layout is recalculated from the pane count, it adapts when you add or close panes. Run it again after any change to restore an even grid.

## Example

Start with one window and open three extra panes with `prefix %` and `prefix "`. Then run:

```
tmux select-layout tiled
```

All four panes now form a 2x2 grid of equal size. Add a fifth pane and run the command again to see the grid rebalance to fit five.

To make it permanent for a session, put the binding in `~/.tmux.conf` and reload with `tmux source-file ~/.tmux.conf`.
