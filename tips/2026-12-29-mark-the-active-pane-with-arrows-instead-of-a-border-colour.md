# Mark the active pane with arrows instead of a border colour

tmux marks the active pane by colouring its border. The `pane-border-indicators` option adds arrow markers on the border that point at the active pane, or switches the marker off entirely. Arrows help when the border colour is hard to see or already means something else in your setup.

## Values

- `colour`: colours the active pane's border (the default)
- `arrows`: draws arrow markers on the borders next to the active pane
- `both`: draws arrows and colours the border
- `off`: shows no active-pane marker

## Example

Set it for the running server and check the value:

```
tmux set -g pane-border-indicators arrows
tmux show-options -g pane-border-indicators
```

To keep it across restarts, add the line to `~/.tmux.conf` and reload it with `tmux source-file ~/.tmux.conf`:

```
set -g pane-border-indicators both
set -g pane-border-style fg=colour239
set -g pane-active-border-style fg=colour208
```

The arrows only appear when a window has at least two panes, because a single pane has no border to mark. Arrows take a column or row of the border, so they can look cramped in very narrow splits.
