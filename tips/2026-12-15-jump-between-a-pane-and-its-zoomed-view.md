# Jump between a pane and its zoomed view

Not covered yet: `prefix + z` zooms a pane, but tmux also lets you toggle the window's zoom state without touching the pane focus. Combining `resize-pane -Z` with a `select-pane` call gives you a one-key "zoom the pane I just came from" move.

## The command

```
tmux resize-pane -Z
```

Run it from a shell or bind it to a key. It toggles zoom on the active pane, so running it twice restores the layout.

## Why it helps

Zoom is per-window, so if you switch panes while zoomed, the new pane becomes the zoomed one. That is useful when you want a quick look at a log pane, then return to your editor pane with the same layout you had before.

## Example

Add this to `~/.tmux.conf`:

```
bind-key Z run-shell "tmux resize-pane -Z"
```

Press `prefix + Z` to zoom the active pane, then press `prefix + Z` again to restore. Since the binding runs as a shell command, it works from any pane, including one you reached through `select-pane`.
