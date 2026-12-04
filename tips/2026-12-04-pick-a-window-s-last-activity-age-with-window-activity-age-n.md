# Pick a window's last-activity age with `#{window_activity_age}` (not in the list)

Actually, not that one — the existing list already has a `window-activity` tip, so here is a different tip instead.

# Turn a single key into a one-line tmux command with `display-message -p` piped to `sh`

tmux can run a shell command and capture its output in one step. With `display-message -p`, you can print the output of any format expression. Combine that with `run-shell` to run arbitrary commands and show the result in the status line, without opening a pane.

Example: show the number of files in the current pane's directory in the status line.

```
bind-key F run-shell "tmux display-message \"files: $(ls -1 '#{pane_current_path}' | wc -l)\""
```

Press `prefix` then `F`. tmux expands `#{pane_current_path}` before the shell runs, so the command counts files in the directory of the pane you are in.

Use `-d 2000` on `display-message` to keep the message visible for 2 seconds, which is useful when the output is longer.
