# Send keys to a pane with a pause between keystrokes using `send-keys -t` and `run-shell sleep`

Some TUIs and serial consoles drop characters when they arrive too fast, and the fix is to pace the input from a script. tmux has no built-in per-key delay for `send-keys`, but you can chain `send-keys` calls with `run-shell "sleep 0.2"` between them, so each keystroke lands before the next one leaves.

## The pattern

Send one key, sleep, send the next. The `run-shell` call blocks the tmux command queue for the sleep duration, which is what creates the gap.

```sh
tmux send-keys -t work:1.2 'l' \; run-shell "sleep 0.2" \; send-keys -t work:1.2 's' \; run-shell "sleep 0.2" \; send-keys -t work:1.2 'Enter'
```

The `\;` separator chains commands into one tmux invocation, so the whole sequence runs in order without extra shell round trips.

## Wrapping it for repeated use

Put the sequence in a small shell function so you can reuse it with any target and delay:

```sh
paced() {
  local target=$1 delay=$2; shift 2
  for key in "$@"; do
    tmux send-keys -t "$target" "$key"
    sleep "$delay"
  done
}

paced work:1.2 0.2 l s Enter
```

Use the shell loop when you need many keys, and the `\;` chain when you want a one-off command you can paste into a keybinding.

## When to use it

Reach for this with a serial console, a slow remote TUI, or any program that mishandles fast input bursts. For normal programs, a single `send-keys` with the full string is faster and does the job.
