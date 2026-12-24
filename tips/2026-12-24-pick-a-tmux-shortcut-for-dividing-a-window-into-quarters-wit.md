# Pick a tmux shortcut for dividing a window into quarters without breaking the layout

Calling the two-step `select-layout tiled` after every split is slow. `tmux` can keep your window balanced automatically, and you can also split a pane into four equal quadrants by chaining two splits.

## The commands

- `prefix` + `%` splits left/right, then `prefix` + `"` splits top/bottom.
- `select-layout tiled` rearranges every pane into an even grid.
- `split-window -h` and `split-window -v` create the splits from the command line.

## Auto-balancing with a hook

`set-hook` runs a command after every pane is created or closed. Pair it with `select-layout tiled` so the grid stays even without you thinking about it:

```
set -g pane-exited[0] 'select-layout tiled'
set-hook -g after-split-window 'select-layout tiled'
```

Add those lines to `~/.tmux.conf`, then run `tmux source-file ~/.tmux.conf`.

## Quarter a pane with a chained split

Bind one key to split the current pane into four equal quadrants. It splits right, then splits each half downward:

```
bind Q split-window -h \; split-window -v -t '{left}' \; split-window -v -t '{right}'
```

Press `prefix` + `Q` and the window fills with four panes in a 2x2 grid.
