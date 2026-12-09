# Send a key n times, then cover the rest of the prose with `send-keys`

tmux's `send-keys` takes a repeat count through the `-N` flag, which sends the key N times in one command. Use it to move the cursor, delete text, or scroll a prompt without typing each keystroke.

Pass `-N` before the key name. The repeat count applies to the key that follows, so `send-keys -t editor -N 5 Left` sends Left five times.

## Example

Delete the last 12 characters of a shell prompt in another pane:

```sh
tmux send-keys -t 2 -N 12 BSpace
```

Move a Vim-style cursor 20 characters right in a pane running a REPL:

```sh
tmux send-keys -t repl -N 20 Right
```

Bind a key that clears the previous word in the current pane by sending Ctrl-W ten times:

```tmux
bind-key W send-keys -N 10 C-w
```

Use the `-N` count with keys that repeat cleanly, such as arrows, BSpace, and C-w. Keys that open a mode, like `Escape` in a vi-mode shell, can behave differently on each press.
