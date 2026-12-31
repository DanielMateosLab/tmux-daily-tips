# Show a tmux window's pane count in its tab title with `window-status-format`

Surface how many panes a window holds directly in its tab, so you can spot split-heavy windows at a glance without switching to them.

## Option

```
set -g window-status-format "#I:#W (#{window_panes})"
set -g window-status-current-format "#[bold]#I:#W (#{window_panes})#[nobold]"
```

`#{window_panes}` expands to the number of panes in the window. Putting it in both the inactive and active formats keeps the count visible on every tab, with the current one bolded for emphasis.

## Why it helps

The window list shows names, but not how crowded each window is. A pane count next to the name tells you which window has a dense split layout and which is a single shell, which is handy when you have many windows open and want to find the busy one quickly.

## Example

Put the lines in `~/.tmux.conf` and reload:

```
set -g window-status-format "#I:#W (#{window_panes})"
set -g window-status-current-format "#[bold]#I:#W (#{window_panes})#[nobold]"
```

```
tmux source-file ~/.tmux.conf
```

With three windows, the status bar might read:

```
1:editor (1)  [2:server (3)]  3:logs (2)
```

Here the bracketed window is current, and window 2 has three panes. Changes to splits update the count the next time the status bar redraws.

## Tip

If you already customize `window-status-format` for other information, append `(#{window_panes})` to your existing format string rather than replacing it.
