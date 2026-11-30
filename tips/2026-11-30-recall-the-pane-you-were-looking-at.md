# Recall the pane you were looking at

The last-pane-or-window jumps (`prefix ;` and `prefix l`) only remember one step back. If you bounce between three panes, you lose the one you left two steps ago. The `choose-tree` view keeps a full list, but it is slow for a quick return. Use a `display-popup` to reopen a numbered list of recently-focused panes from a short history you record yourself.

Record focus changes with a hook, then show the history with a popup:

```tmux
set-hook -g pane-focus-in 'run-shell "echo \"#{session_name}:#{window_index}.#{pane_index}\" >> /tmp/tmux-pane-history.txt; tail -n 20 /tmp/tmux-pane-history.txt | awk \"!seen[\\$0]++\" | tac > /tmp/tmux-pane-history.uniq.txt; mv /tmp/tmux-pane-history.uniq.txt /tmp/tmux-pane-history.txt"'

bind-key Tab display-popup -E -w 50% -h 40% "tac /tmp/tmux-pane-history.txt | awk '!seen[\$0]++' | nl -w2 | fzf --prompt='pane> ' | awk '{print \$2}' | xargs -r -I{} tmux switch-client -t {}"
```

Press `prefix Tab` to open the popup. Pick a line with the arrow keys and press Enter, and tmux switches to that session, window, and pane. Press `Esc` to close it without switching.

The hook appends each pane you focus to a file and keeps the last 20 unique entries, newest first. The popup reads that file, removes duplicates, numbers the lines, and passes your selection to `fzf`. Install `fzf` with `brew install fzf` first. Without it, the popup exits with an error.

If the popup is too noisy, drop the `-h 40%` argument to let it size itself. Change `tail -n 20` to keep more or fewer entries.
