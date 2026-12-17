# Unlink a window from one session without killing it

`unlink-window` removes a window from one session and leaves it running in any other session that still links to it.

## Command

```
tmux unlink-window [-k] [-t target-window]
```

## Explanation

After `link-window` puts one window into two sessions, both sessions show the same panes and processes. `unlink-window` drops the link from the target session only. If no other session holds the window, tmux refuses to unlink it unless you pass `-k`, which kills the window instead. Leave out `-k` unless you want the window gone.

## Example

Bind the command to a key so the current window leaves the session you're in:

```
bind U unlink-window
```

Suppose window 3 of `work` is also linked into `scratch`. Press `prefix U` while window 3 is active in `work`, and the window disappears from `work` but keeps running in `scratch`. To remove it from a specific session from anywhere, target it directly:

```
tmux unlink-window -t work:3
```

Check the result with `tmux list-windows -a`, which lists every window with its session name, so you can confirm the window still appears under `scratch`.
