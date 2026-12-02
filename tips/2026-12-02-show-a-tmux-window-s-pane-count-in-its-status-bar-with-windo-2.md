# Show a tmux window's pane count in its status bar with `#{window_panes}`

Use the `#{window_panes}` format variable in `status-right` or `window-status-format` to see how many panes each window holds, without running a command. tmux expands the variable on every status refresh, so the count stays current as you split and close panes.

The variable is a window-level format, so it works in any format string that tmux evaluates for a window. Put it in `window-status-format` to tag each window in the list, or in `status-right` to show the active window's count.

Add this to `~/.tmux.conf`:

```
set -g window-status-format "#I:#W [#{window_panes}]"
set -g window-status-current-format "#I:#W [#{window_panes}]"
```

Reload the config:

```
tmux source-file ~/.tmux.conf
```

Example: a window named `editor` with three panes shows as `2:editor [3]` in the status bar. Split it with `prefix %` and the bracket updates to `[4]` on the next refresh. Other windows keep their own counts, because `#{window_panes}` reads each window separately.

To check the value from a shell before editing your config, run:

```
tmux display-message -p -t editor '#{window_panes}'
```
