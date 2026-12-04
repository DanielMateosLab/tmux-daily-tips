# Show a tmux window's pane count in its status bar with `#{window_panes}`

The `#{window_panes}` format variable expands to the number of panes in a window. Put it in `window-status-format` and every tab shows its pane count without running a script.

Add this to `~/.tmux.conf`:

```
set -g window-status-format " #I:#W (#{window_panes}) "
set -g window-status-current-format " #I:#W (#{window_panes}) "
```

Reload the config with `tmux source-file ~/.tmux.conf`. Each window tab now reads something like `1:editor (3)`, where the number in parentheses is the pane count.

To show the count only when a window has more than one pane, wrap it in a conditional with `#{?condition,then,else}`:

```
set -g window-status-format " #I:#W#{?#{>:#{window_panes},1}, [#{window_panes}],} "
```

This appends ` [N]` only to split windows, so single-pane windows stay clean. Use `window-status-current-format` with the same expression to keep the active tab consistent.
