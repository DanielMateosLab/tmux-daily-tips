# Pick a tmux shortcut for dividing a window into quarters

The `select-layout tiled` preset arranges every pane in a grid, which gives you four equal quadrants when a window has four panes. Earlier tips cover cycling layouts and applying the even layout, so this one covers picking the quadrant layout by name from a key.

## The command

```
tmux select-layout tiled
```

Bind it to a key in `~/.tmux.conf` so one keypress rebuilds the grid:

```
bind T select-layout tiled
```

## Why it helps

`tiled` sorts panes into the most square grid that fits. Two panes become side by side, three become two over one, and four become a 2x2 grid. It works on any pane count, so you can reach for it after splitting without counting how many splits you made.

## Example

Start with a window that has four panes stacked in one column. Press `prefix T` and the panes rearrange into a 2x2 grid. Each pane keeps its shell and scrollback, because `select-layout` only moves panes and never restarts them.

Run the command once from the prompt to test it before you bind the key:

```
tmux select-layout tiled
```

If the grid looks off after adding a fifth or sixth pane, run the same command again. It recalculates the whole window each time.
