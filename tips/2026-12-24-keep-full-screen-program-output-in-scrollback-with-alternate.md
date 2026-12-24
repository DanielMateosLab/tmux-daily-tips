# Keep full-screen program output in scrollback with `alternate-screen`

Set `alternate-screen` to `off` so programs like `less`, `vim`, and `htop` draw on the main screen instead of tmux's alternate screen buffer.

By default, a full-screen program switches the pane to a separate buffer. When it exits, the pane returns to the shell and the program's output disappears. With the option off, the program draws on the main screen, so its frames stay in the scrollback, and you can scroll back or search them in copy mode.

Add the line to `~/.tmux.conf`, then reload the config:

```tmux
set -g alternate-screen off
```

```sh
tmux source-file ~/.tmux.conf
```

Example: run `less -X` on a file, quit with `q`, then press `prefix` + `[` and scroll up. The last screen of `less` remains in the history. The `-X` flag stops `less` from clearing the screen on exit, which is why its frame survives.

The trade-off is clutter. Programs that redraw constantly, such as `htop` or `watch`, add every frame to the scrollback, so the history fills faster. To go back to the default, run `tmux set -g alternate-screen on` or remove the line and reload.
