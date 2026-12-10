# Send keys to a pane and wait between keystrokes with `send-keys -X` repeat counts

Pass a repeat count before `-X` to run a copy-mode command several times in one call.

**Command:** `tmux send-keys -X -N <count> <copy-mode-command>`

`-N` sets how many times the copy-mode command runs. Without it, tmux runs the command once. The count works with commands such as `cursor-down`, `scroll-up`, `halfpage-down`, and `search-forward`, so you can move or scroll a known distance from a script.

## Example

Start copy mode in a pane, scroll up 20 lines, then jump to the top of the history:

```sh
tmux copy-mode -t work:0.1
tmux send-keys -t work:0.1 -X -N 20 scroll-up
tmux send-keys -t work:0.1 -X history-top
```

To step through the next five matches of a search you already started, run:

```sh
tmux send-keys -t work:0.1 -X -N 5 search-again
```

Use `-N` with `send-keys -X` when a script needs to move a fixed distance inside copy mode. It avoids sending raw cursor keys and depends only on the copy-mode command names.
