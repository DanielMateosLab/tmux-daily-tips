# Send Keys to a Pane With a Pause Between Keystrokes

The last tip used `send-keys -l` for literal text. For a slow remote shell, an interactive installer, or a TUI that drops input bursts, you want each keystroke delivered on its own. You can script that with `run-shell` and `sleep`, but the cleaner route is to chain `send-keys` calls with `\;` and insert `run-shell "sleep 0.2"` between them.

The pattern below sends `y` and Enter with a 0.2 second gap, which is enough for a prompt to redraw before the second key lands.

## Example

Run this from another pane or a shell outside the target:

```
tmux send-keys -t build:0.1 'y' \; run-shell 'sleep 0.2' \; send-keys -t build:0.1 Enter
```

Each `\;` separates one tmux command from the next, so tmux runs them in order from a single invocation. The `run-shell` step blocks the chain for the given time because tmux waits for the shell command to finish before running the next command.

To reuse this, bind it to a key in `~/.tmux.conf`:

```
bind-key Y send-keys -t build:0.1 'y' \; run-shell 'sleep 0.2' \; send-keys -t build:0.1 Enter
```

Press `prefix` then `Y` to answer a confirmation prompt in the pane without switching to it. Adjust `0.2` upward if the target app drops the second key.
