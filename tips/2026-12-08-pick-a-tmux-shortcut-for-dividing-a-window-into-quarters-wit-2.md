# Pick a tmux shortcut for dividing a window into quarters with select-layout tiled

Run `select-layout tiled` to arrange every pane in the current window into a grid of roughly equal cells. With four panes you get a 2×2 grid. Tiled is one of tmux's five built-in layout presets, but this tip covers the one-off command you can bind to a key, not the cycle-through shortcut already documented elsewhere.

## The command

```
tmux select-layout tiled
```

Inside a running session, bind it to a key so you can apply it without typing:

```
bind-key T select-layout tiled
```

After reloading your config with `tmux source-file ~/.tmux.conf`, press `prefix` then `T` to tile the current window.

## Why it helps

Tiled layout divides the window space evenly in both directions. The main and side panes that other presets create are sized unequally, while tiled gives every pane the same width and height as far as the window allows. The layout adjusts automatically when you add or remove panes, so you can call it again after a split or a kill to rebalance the grid.

## Example

Start with three panes stacked in a single column, then press `prefix` `T`:

```
+-----------------+        +--------+--------+
|                 |        |        |        |
|                 |  --->  | pane 1 | pane 2 |
+-----------------+        |        |        |
|                 |        +--------+--------+
+-----------------+        |     pane 3      |
|                 |        |                 |
+-----------------+        +-----------------+
```

Each pane now takes a comparable share of the window, and your three panes sit in a grid that you can navigate with `prefix` and the arrow keys.
