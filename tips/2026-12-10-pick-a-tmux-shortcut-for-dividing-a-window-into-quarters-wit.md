# Pick a tmux shortcut for dividing a window into quarters with select-layout tiled

Scratch that: the tile layout already covers this, so here is a different tip.

# Keep the pane you're typing in visible with display-panes-time

Typing a long command while another pane flashes output can be disorienting, and the default `display-panes` overlay vanishes after a second. You can extend how long pane numbers stay on screen with `display-panes-time`, which controls the duration in milliseconds.

## The option

```
set -g display-panes-time 4000
```

This sets the overlay to remain for four seconds instead of the default one second. You can apply it at runtime without editing your config:

```
tmux set -g display-panes-time 4000
```

## Example

Add the line to `~/.tmux.conf`, then reload with `prefix` + `:` and `source-file ~/.tmux.conf`. Press `prefix` + `q` to show the pane numbers, and you have four seconds to type the number you want before the overlay disappears. Pair it with a longer `display-panes-colour` to make the numbers easier to spot at a glance.
