# Show a tmux window's pane count in its status bar with `#{window_panes}`

Format variables like `#{window_panes}` expand to the value for each window, so the status bar can show how many panes a window holds without running any command. Set it in `status-right` or in `window-status-format` to see the count on every window tab.

Add this to `~/.tmux.conf`:

```tmux
set -g window-status-format " #I:#W (#{window_panes}) "
set -g window-status-current-format " #I:#W (#{window_panes}) "
```

Reload with `prefix` then `:source-file ~/.tmux.conf`, or run `tmux source-file ~/.tmux.conf` from a shell. Each window tab now reads something like `1:editor (3)`, where the number in parentheses is the pane count.

The two options differ only in which window they style. `window-status-format` covers inactive windows and `window-status-current-format` covers the active one. Setting both keeps the count visible whichever window has focus.

Example: with a window split into three panes, the tab reads `2:logs (3)`. Closing a pane updates the count on the next status refresh, so no manual action is needed.
