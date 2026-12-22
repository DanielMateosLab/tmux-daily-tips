# Pick a tmux shortcut for dividing a window into quarters with select-layout tiled

`select-layout tiled` (bound by default to `prefix` + `M-5`, or reachable through `prefix` + `Space` cycling) arranges every pane in a window into an even grid. With four panes, that grid is a 2×2 quarter split. The tip here is to bind a single key that applies the tiled layout directly, so quartering a window takes one keystroke after the panes exist.

Add this line to `~/.tmux.conf`:

```
bind-key Q select-layout tiled
```

Then reload with `tmux source-file ~/.tmux.conf` or `prefix` + `r` if you have that bound.

## Example

Start with a window that has four panes stacked unevenly, some split horizontally, some vertically. Press `prefix` + `Q`, and tmux rearranges all four into an even 2×2 grid. Press it again after adding or closing panes, and the grid rebalances to fit the new count.

The `tiled` layout does not preserve your sizes, so use it when you want an even grid and not a custom arrangement. For a saved arrangement you can return to, see the layout tips that use `select-layout` with a saved layout string.
