# Show a tmux window's pane count in its window name with `#{window_panes}`

Use `rename-window` with a format string to append the pane count to a window's name, so `editor` becomes `editor [3]` at a glance.

Window names set by `rename-window` are static, so this approach only makes sense when you pair it with `automatic-rename off` for that window. Otherwise tmux overwrites the name as the running command changes. The format `#{window_panes}` expands to the number of panes in the window at the moment the expansion runs.

## Example

Run this in the window you want to label, from the command prompt (`prefix :`):

```
rename-window -t :. "#{window_name} [#{window_panes}]"
```

To keep the count current as you split and kill panes, bind a key that re-applies the label after each change:

```
bind-key -T prefix % split-window -h \; rename-window "#{window_name}" \; refresh-client -S
```

Or, if you only want a one-off label for the current window, drop the automatic renaming and set the name directly:

```
set-option -w automatic-rename off
rename-window "build [#{window_panes}]"
```

Check the result with `display-message -p "#{window_name}"`. The window list in the status bar now shows the count next to the name, and it updates each time you run the command again.
