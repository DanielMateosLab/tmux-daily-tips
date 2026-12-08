# Pick a tmux shortcut for dividing a window into quarters with select-layout tiled

Running `select-layout tiled` arranges every pane in a window into an even grid. With four panes, that grid is a two-by-two quarter split. The layout is recalculated from the pane count, so you never size panes by hand.

## The command

```
tmux select-layout tiled
```

The prefix shortcut is `prefix + Space` only when you have cycled to the tiled preset, so for a direct binding, use `select-layout` with the `tiled` argument.

## Binding it to a key

Add this line to `~/.tmux.conf`:

```
bind-key Q select-layout tiled
```

Reload the config with `prefix + r` or `tmux source-file ~/.tmux.conf`. Now `prefix + Q` snaps the current window into a grid.

## Example

Split a window three times, then arrange the panes:

```
tmux new-session -d -s work
tmux split-window -t work
tmux split-window -t work
tmux split-window -t work
tmux select-layout -t work tiled
tmux attach -t work
```

The four panes now form a 2x2 grid. Each pane takes an equal share of the window width and height, and new splits keep the grid balanced when you run `select-layout tiled` again.
