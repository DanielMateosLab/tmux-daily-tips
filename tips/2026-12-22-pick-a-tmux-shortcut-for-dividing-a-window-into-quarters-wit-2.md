# Pick a tmux shortcut for dividing a window into quarters with select-layout tiled

The tiled layout arranges every pane in a window into a near-equal grid, so four panes become a 2x2 square. Run `prefix + space` to cycle layouts until tiled appears, or call it directly with `select-layout tiled`.

## The command

```
select-layout tiled
```

Bind it to a key so one press rebuilds the grid:

```
bind T select-layout tiled
```

## Why it helps

Tmux splits halve the pane you split, so after a few splits the panes end up uneven. `tiled` discards those sizes and divides the window evenly across rows and columns. Tmux picks the row and column counts from the pane count, so the grid stays as square as the number of panes allows.

## Example

Start with three panes stacked in a single column. Press `prefix + T` and the window becomes two rows: two panes on top and one spanning the bottom, with each pane sized evenly. Add a fourth pane with `prefix + %` and press `prefix + T` again to get a clean 2x2 grid.

Add the binding to `~/.tmux.conf` and reload with `prefix + r` if you have a reload binding, or run `tmux source-file ~/.tmux.conf`.
