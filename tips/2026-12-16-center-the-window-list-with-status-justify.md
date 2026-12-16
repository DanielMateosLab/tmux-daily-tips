# Center the window list with status-justify

`status-justify` controls where the window list sits in the status bar. The default is `left`. Setting it to `centre` places the list in the middle of the space between the left and right status text. Setting it to `absolute-centre` centers the list on the full width of the bar, which keeps it fixed even when the status text on either side changes length. `absolute-centre` needs a recent tmux, so check your version with `tmux -V` first.

Apply the change to the running server from any shell:

```
tmux set -g status-justify absolute-centre
```

Or press `prefix` then `:` and type the same command at the command prompt.

To keep it across restarts, add the line to `~/.tmux.conf` with your other status settings:

```
set -g status-left "[#S] "
set -g status-right "%H:%M %a %d %b"
set -g status-justify absolute-centre
```

With this config, the session name sits at the left edge, the clock at the right edge, and the window list stays centered between them. Run `tmux source-file ~/.tmux.conf` to reload the file without restarting the server.
