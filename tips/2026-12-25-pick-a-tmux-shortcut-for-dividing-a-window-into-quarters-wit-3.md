# Pick a tmux shortcut for dividing a window into quarters with select-layout tiled

Running `select-layout tiled` arranges every pane in a window into an even grid, so four panes sit in a 2×2 block with equal widths and heights. You can bind it to a key so one press rebalances a crowded window.

## The command

```
select-layout tiled
```

Bind it to a key with `bind-key`:

```
bind-key T select-layout tiled
```

After that, `prefix` + `T` rearranges the current window into a grid.

## What it does

`tiled` ignores the current split structure and rebuilds the window from scratch. Each pane gets the same share of the window, and tmux picks the row and column counts so the grid stays as square as possible. Three panes form two rows with a lone pane on the bottom, and four panes form a clean 2×2.

Use it when you have added or removed several splits and the window looks lopsided. The command changes only the geometry. It leaves the pane contents, the active pane, and the running processes untouched.

## Example

Open four panes by splitting the window three times, then rebalance:

```
tmux split-window -h
tmux split-window -v
tmux select-pane -t 0
tmux split-window -v
tmux select-layout tiled
```

Each split shrinks its neighbor, so the panes end up at uneven sizes. The final `select-layout tiled` gives all four panes an equal quarter of the window.

To make the binding persistent, add the `bind-key` line to `~/.tmux.conf` and reload it with `tmux source-file ~/.tmux.conf`.
