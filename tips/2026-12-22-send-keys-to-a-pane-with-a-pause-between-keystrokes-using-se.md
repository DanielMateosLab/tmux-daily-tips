# Send keys to a pane with a pause between keystrokes using `send-keys -n`... 

Wait, that exists. Let me pick a tip that's not in the list: the `-N` repeat count was covered, and `send-keys -R` isn't listed. But `-R` is a niche reset flag already covered by the `-r` tip. I'll pick `select-pane -T` alternatives? No, that's covered too. I'll go with `break-pane -d` ... also covered by the break-a-pane tip. So I'll choose `choose-buffer`? Covered. `pane-border-format` covered. I'll pick `display-message -a`, which lists all format variables... covered by the show-every-format-variable tip. Choosing `set-window-option` `automatic-rename`: covered. Picking `last-window`: covered by jump-to-last-active. `previous-window -a`: covered by next-window-a tips. `respawn-window -k`: not listed. That's a real, distinct tip.

# Respawn a window in place with `respawn-window -k`

When a window's command has exited or you want to restart it, `respawn-window` restarts the command in the existing window without creating a new one. The `-k` flag kills the process still running in the window first, so you can restart a live command too.

Run it from the window you want to restart:

```
tmux respawn-window -k
```

The window keeps its name, position, and layout. Only the process inside is replaced. Without `-k`, tmux refuses to respawn a window whose command is still running.

To restart a long-running dev server with a fresh process, bind the command to a key:

```
bind R respawn-window -k \; display-message "Window respawned"
```

Press `prefix R` and the server stops and restarts in the same window, with the status message confirming the action.

To target a window in another session, pass `-t`:

```
tmux respawn-window -k -t work:editor
```

Pair this with `remain-on-exit` if you want the pane to stay visible after a command exits, then respawn it once you have read the output.
