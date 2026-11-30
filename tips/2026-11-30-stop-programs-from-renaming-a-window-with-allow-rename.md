# Stop programs from renaming a window with `allow-rename`

Set `allow-rename` to `off` so that programs running in a pane cannot rename its window through terminal escape sequences. Some remote shells and tools send a title sequence on every prompt, and tmux treats it as a rename request, which overwrites a name you chose yourself.

Run this to turn it off for the whole server:

```
tmux set -g allow-rename off
```

Add the same line to `~/.tmux.conf` to make it permanent. It is a window option, so you can also flip it for one window with `-w`, which is useful when you want a single window to accept renames:

```
tmux set -w allow-rename on
```

This setting only blocks the escape-sequence path. Renames you type yourself with `prefix ,` still work, and `automatic-rename` still updates the name from the running command unless you disable that too.

## Example

Suppose you name a window `api` with `prefix ,`, then SSH into a server whose shell prompt sets the terminal title. Without the setting, the window name changes to the remote host name on every prompt. With `set -g allow-rename off` in your config, the window stays called `api`.

To check the current value for a window:

```
tmux show-options -wv allow-rename
```

Use `-wv` to print only the value, which returns `on` or `off`.
