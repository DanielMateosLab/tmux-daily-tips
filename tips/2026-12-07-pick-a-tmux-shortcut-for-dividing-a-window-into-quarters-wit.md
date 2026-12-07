# Pick a tmux shortcut for dividing a window into quarters with select-layout tiled

`select-layout tiled` rearranges every pane in the current window into an even grid, so four panes sit in a 2×2 layout with equal widths and heights. You can bind it to a key so one press turns a messy window into a quarter-split grid.

## The command

```
tmux select-layout tiled
```

The `tiled` preset places panes as close to square as possible. With four panes it makes a 2×2 grid, with nine it makes 3×3, and any remainder fills the last row.

## Binding it to a key

Add this to `~/.tmux.conf`:

```
bind T select-layout tiled
```

Then reload with `tmux source-file ~/.tmux.conf` or press `prefix` `:` and run `source-file ~/.tmux.conf`. Pressing `prefix` `T` now re-tiles the current window.

## Example

Start with a window holding four panes created by repeated splits, which leaves them uneven:

```
tmux new-session -d -s work
tmux split-window -t work -h
tmux split-window -t work -v
tmux split-window -t work:0.0 -v
tmux select-layout -t work:0 tiled
tmux attach -t work
```

After the `select-layout` line each of the four panes gets an equal quarter of the window. Run `prefix` `T` later to restore the grid after you resize or close a pane.
