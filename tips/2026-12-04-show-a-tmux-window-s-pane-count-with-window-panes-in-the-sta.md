# Show a tmux window's pane count with `#{window_panes}` in the status bar

Tmux tracks each window's pane count in the format variable `window_panes`. Put it in `status-right` or `window-status-format` and you get a live count without running any command.

Add this to `~/.tmux.conf`:

```
set -g status-right "#{?#{>:#{window_panes},1},#{window_panes} panes,} | %H:%M"
```

The conditional `#{?...}` hides the label for single-pane windows, so only split windows show a count. Reload with `tmux source-file ~/.tmux.conf`.

To see the same number in each window tab, set it in `window-status-format` instead:

```
set -g window-status-format " #I:#W (#{window_panes}) "
```

Use `#{window_panes}` for the current window, and `#{session_windows}` if you want the number of windows in the session instead.
