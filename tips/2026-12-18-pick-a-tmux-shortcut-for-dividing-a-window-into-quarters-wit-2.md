# Pick a tmux shortcut for dividing a window into quarters with `select-layout tiled`

Tmux's `tiled` layout arranges every pane in an evenly sized grid, which gives a quick four-way split when you already have four panes open. Use it when you want the panes equal in both directions without resizing each one by hand.

## The command

```
select-layout tiled
```

Bound to a key in `~/.tmux.conf`:

```
bind T select-layout tiled
```

Press `prefix` then `T` to apply the grid.

## Why it helps

The `tiled` preset spreads panes across rows and columns so each one gets roughly the same width and height. Tmux picks the grid shape from the pane count, so four panes always become a 2×2 block. Adding or closing a pane and reapplying the layout rebalances the whole window in one keystroke.

## Example

Start with a window holding four panes split at random sizes. Run:

```
tmux select-layout tiled
```

Each pane now occupies one quadrant of the window. To rebalance after closing one pane, run the same command again.
