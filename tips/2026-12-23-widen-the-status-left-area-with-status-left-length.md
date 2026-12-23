# Widen the status-left area with `status-left-length`

tmux cuts `status-left` off after a fixed number of characters, so long session names get truncated. The default `status-left-length` is 10, which turns a session called `payments-api-staging` into `payments-a`.

## Command

```
tmux set -g status-left-length 40
```

To check the value currently in effect, run `tmux show -gv status-left-length`.

## Explanation

`status-left-length` is a session option. `set -g` sets the default for every session, and `set -t <session>` overrides it for one session. Pick a number at least as long as your longest `#S` plus any prefix text you add. The same logic applies to `status-right-length`, which defaults to 40.

## Example

Add these lines to `~/.tmux.conf`:

```
set -g status-left-length 40
set -g status-left "#[bold][#S] "
```

Reload the config without restarting tmux:

```
tmux source-file ~/.tmux.conf
```

With the longer limit, a session named `payments-api-staging` shows its full name in the status bar.
