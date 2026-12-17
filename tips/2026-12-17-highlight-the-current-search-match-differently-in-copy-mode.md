# Highlight the current search match differently in copy mode

Set `copy-mode-match-style` and `copy-mode-current-match-style` to color every search hit one way and the hit under the cursor another way. By default, copy mode paints all matches the same color, so a long scrollback makes it hard to tell which hit you are on.

The first option styles the other matches, and the second styles the match at the cursor. Both take the same style strings as other tmux options, such as `fg=`, `bg=`, and `bold`. The highlights appear only while a search is active. These options need tmux 2.9 or newer.

Add these lines to `~/.tmux.conf`:

```
set -g copy-mode-match-style 'bg=blue,fg=white'
set -g copy-mode-current-match-style 'bg=yellow,fg=black,bold'
```

Reload the file with `tmux source-file ~/.tmux.conf`, or run `source-file ~/.tmux.conf` from the command prompt with `prefix :`.

For example, press `prefix [` to enter copy mode, then type `/error` and press Enter. Every hit turns blue, and the hit under the cursor turns yellow. Press `n` to step to the next hit, and the yellow highlight moves with the cursor, so you always know which hit you are reading.
