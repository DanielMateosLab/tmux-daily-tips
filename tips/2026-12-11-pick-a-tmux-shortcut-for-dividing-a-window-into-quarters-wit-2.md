# Pick a tmux shortcut for dividing a window into quarters with select-layout tiled

The `select-layout tiled` command arranges every pane in a window into a near-equal grid, so four panes form a 2×2 square. The existing tips cover cycling presets and even layouts, but this one shows how to reach the grid in one keystroke by binding it to a key of your choice.

## The command

```
tmux select-layout tiled
```

Bind it to a prefix key in `~/.tmux.conf`:

```
bind-key T select-layout tiled
```

Press `prefix` then `T` to rearrange the current window into a tiled grid.

## Why it helps

Tiled layout ignores the current split geometry and recomputes the grid from the pane count. Three panes produce two on top and one spanning the bottom. Five panes produce a 3-and-2 arrangement. You never have to measure or resize anything to get an even grid.

## Example

Start with four panes split unevenly, some tall and some narrow. Press `prefix` then `T`. The window reflows into four equal quadrants, and each pane keeps its running shell and scrollback. Press `prefix` then `T` again after adding or closing a pane to rebalance without touching the mouse.

To make the binding repeatable without re-pressing the prefix, add the `-r` flag:

```
bind-key -r T select-layout tiled
```
