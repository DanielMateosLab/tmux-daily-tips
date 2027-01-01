# Lock Every Attached Client at Once with `lock-server`

**Command:** `tmux lock-server` (alias: `tmux lock`)

`lock-server` locks every client attached to the tmux server in one step. Each client runs the `lock-command` option, which defaults to a screen locker. This is different from `lock-session`, which locks only one session's clients.

## Example

Bind it to a prefix key so you can lock everything before stepping away:

```tmux
bind X lock-server
```

Then press `prefix` + `X`. Every attached terminal is locked until you unlock it through the locker.

To choose the locker yourself, set `lock-command` to any terminal locker installed on your system:

```tmux
set -g lock-command "vlock"
```

To lock automatically after inactivity, combine it with `lock-after-time`:

```tmux
set -g lock-after-time 600
```

This locks all clients after 600 seconds (10 minutes) without input.

## Notes

- `lock-server` affects the whole server, so use `lock-session` if you only want to lock one session.
- Run `tmux show-options -g lock-command` to check which locker is configured.
