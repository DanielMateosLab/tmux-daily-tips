# Clean up orphaned sessions automatically with destroy-unattached

Set `destroy-unattached` to `on` and tmux destroys a session as soon as its last client detaches, so forgotten sessions stop piling up.

```sh
tmux set -g destroy-unattached on
```

By default, tmux keeps a session running after you detach from it, so throwaway sessions accumulate until you kill them by hand. The option accepts four values:

- `off` (default): detached sessions survive.
- `on`: a session with no attached clients is destroyed.
- `keep-last`: works like `on`, but tmux never destroys the last remaining session.
- `keep-group`: works like `on`, but grouped sessions are kept. See `man tmux` for the exact rule.

`keep-last` is a safe choice for a config file because it still cleans up extra sessions while leaving one running.

Add this line to `~/.tmux.conf` and reload it with `tmux source-file ~/.tmux.conf`:

```
set -g destroy-unattached keep-last
```

To try it on one session first, create a scratch session, set the option on it, and attach:

```sh
tmux new-session -d -s scratch
tmux set -t scratch destroy-unattached on
tmux attach -t scratch
```

Press `prefix` then `d` to detach. The `scratch` session is destroyed at that point, and `tmux ls` no longer lists it.
