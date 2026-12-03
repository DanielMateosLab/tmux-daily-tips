# Send keys to a pane with a pause between keystrokes

Some terminal programs drop or mangle input that arrives all at once, so `send-keys` can be paced by splitting the keys into separate calls with `sleep` in between. The shell runs each `tmux send-keys` in sequence, so the target pane receives each keystroke as its own event.

## The pattern

Run `run-shell` with a short shell loop that sends one key, sleeps, and repeats:

```
tmux run-shell 'for k in h e l l o; do tmux send-keys -t target "$k"; sleep 0.2; done; tmux send-keys -t target Enter'
```

The `-t target` value is any pane address, such as `work:1.2`. The `sleep 0.2` interval sets the gap, and you can lower or raise it for slower or faster consumers.

## A practical example

Feed a slow serial console, such as a device on `/dev/ttyUSB0` running through a pane, one character at a time:

```
tmux run-shell 'for c in s t a t u s; do tmux send-keys -t console "$c"; sleep 0.3; done; tmux send-keys -t console Enter'
```

Bind it to a key so you can reuse it:

```
bind-key S run-shell 'for c in s t a t u s; do tmux send-keys -t console "$c"; sleep 0.3; done; tmux send-keys -t console Enter'
```

## Tip

`run-shell` runs in the background, so the call returns at once and the keys keep arriving after you return to your prompt. Use `send-keys -l` in the loop if a key looks like a tmux name, such as `Enter`, so tmux does not interpret it.
