# Find the Pane Count of a Window Before Checking the Status Line

Windows expose their pane count through the `#{window_panes}` format variable, which you can read on demand without changing any status bar setting. Run `display-message` with `-p` to print it to stdout, or pass a target with `-t` to read another window.

```sh
tmux display-message -p -t mysession:2 '#{window_panes} panes in #{window_name}'
```

Run that from any shell, including a script, and tmux prints something like `3 panes in build`. Scripts can capture the value with `$(...)` and branch on it, for example to skip a notification when a window holds only one pane. The same variable works inside `if-shell` or `if -F` conditions, so you can test `#{>:#{window_panes},1}` before running a command.

To see the count for the window you are in, drop `-t`. tmux uses the current client's active window as the default target.
