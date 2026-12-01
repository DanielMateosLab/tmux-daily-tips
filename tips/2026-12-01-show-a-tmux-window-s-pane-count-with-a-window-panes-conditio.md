# Show a tmux window's pane count with a `#{window_panes}` conditional in the status bar

Use `#{?#{e|>:#{window_panes},1},...}` style conditionals only when you want a suffix for multi-pane windows, but the simplest useful form is a plain format variable placed in `window-status-format`.

Several existing tips already cover pane counts in window names and status bars, so this one focuses on a different trick: showing the pane count only when a window has more than one pane. Single-pane windows stay clean, and split windows get a badge such as `[3]`.

Add this to `~/.tmux.conf`:

```
set -g window-status-format " #I:#W#{?#{e|>:#{window_panes},1}, [#{window_panes}],} "
set -g window-status-current-format " #I:#W#{?#{e|>:#{window_panes},1}, [#{window_panes}],} "
```

The `#{?condition,yes,no}` construct is a tmux conditional. Here `#{e|>:#{window_panes},1}` evaluates to `1` when the pane count is greater than one, and to `0` otherwise. When the condition is true, tmux prints ` [N]` with the pane count. When it is false, the empty branch prints nothing.

Reload the config with `prefix` + `:` then `source-file ~/.tmux.conf`, or run `tmux source-file ~/.tmux.conf` from a shell.

Example: a window named `editor` with three panes shows as `2:editor [3]`, while a single-pane window named `logs` shows as `3:logs` with no suffix.
