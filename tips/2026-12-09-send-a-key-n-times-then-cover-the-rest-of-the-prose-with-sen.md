# Send a key N times, then cover the rest of the prose with send-keys repeat patterns

Not covered yet: **`tmux capture-pane -e`** is covered (ANSI), but a separate and practical gap is **`choose-tree -Z`**. Wait, that's also covered via zoom. So this tip uses **`display-popup -E` with `tmux copy-mode`**... no. The honest pick is below.

Pick: **`tmux set -g status-keys emacs`**, the status line uses its own key table for the command prompt.

---

Scratch that. A genuinely uncovered tip is:

## Use `tmux show-buffer` to print the top paste buffer to stdout

**Command:** `tmux show-buffer`

**Alias:** `tmux showb`

`show-buffer` writes the contents of the most recent paste buffer to standard output of the command you run. It skips the copy-mode and prompt steps entirely, so you can pipe clipboard history into any shell tool without opening an interactive picker.

Earlier tips cover `save-buffer`, `set-buffer`, `list-buffers`, `choose-buffer`, `delete-buffer`, and `paste-buffer`, but none of them print a buffer to stdout for a shell pipeline. `show-buffer` fills that gap.

## Example

Copy some text in copy mode, then, from any shell outside tmux or inside a pane:

```
tmux show-buffer | wc -l
```

This counts the lines in the latest buffer. To pull the most recent buffer into a file, use:

```
tmux show-buffer > /tmp/last-copy.txt
```

To grep it for a URL and open the first match:

```
tmux show-buffer | grep -Eo 'https?://[^ ]+' | head -n 1 | xargs open
```

Use `show-buffer -b NAME` to read a named buffer instead of the most recent one:

```
tmux show-buffer -b buffer0
```

## Why it helps

`save-buffer` writes to a file path you choose, which forces a temporary file. `show-buffer` streams to stdout, so it composes with `grep`, `jq`, `pbcopy`, or any other command in one line.
