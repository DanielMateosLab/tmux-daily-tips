# Pick a tmux shortcut for dividing a window into quarters with `select-layout tiled`

The `tiled` layout arranges every pane in a window into an even grid, so four panes sit in a two-by-two block with equal width and height. Use `select-layout tiled` when you want this grid from the command line, and bind it to a key when you reach for it often.

## Command

```
select-layout tiled
```

Run it from the prompt with `prefix :`, or bind it to a key in `~/.tmux.conf`:

```
bind T select-layout tiled
```

With that binding, `prefix T` reflows the current window into a grid.

## Explanation

The `tiled` preset is one of tmux's built-in layouts. It ignores how the panes were split and recalculates every size, so you do not need to resize anything by hand. Tiled layouts work well with four or more panes, while two or three panes look better in `even-horizontal` or `main-vertical`. The preset also keeps the active pane selected, so typing continues in the same pane after the reflow.

## Example

Start with a window that has four panes stacked unevenly after several splits. Press `prefix T` and the panes rearrange into a two-by-two grid of equal size. Press `prefix Space` afterward to cycle to other presets if the grid does not suit the task.
