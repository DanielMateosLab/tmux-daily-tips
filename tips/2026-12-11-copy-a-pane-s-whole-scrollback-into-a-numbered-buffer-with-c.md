# Copy a pane's whole scrollback into a numbered buffer with `capture-pane -S -`

Tmux's `capture-pane` normally grabs only the visible screen. Add `-S -` and it captures the entire scrollback history, from the oldest line to the bottom of the pane. Combined with `-b` you can store that text in a named buffer instead of printing it.

## Command

```
tmux capture-pane -p -S - -t {pane}
```

- `-p` prints the result to stdout instead of storing it in a buffer.
- `-S -` sets the start line to the very beginning of the history.
- `-t` picks the pane (defaults to the current one).

## Example

Dump the full history of the current pane into a file for grepping later:

```
tmux capture-pane -p -S - > ~/pane-history.txt
```

Or keep it inside tmux, where it can be pasted later with `prefix ]`:

```
tmux capture-pane -b history -S -
tmux show-buffer -b history | wc -l
```

The first line fills the buffer named `history`. The second counts how many lines it holds, which tells you how much scrollback the pane kept. Pair this with `history-limit` (see the existing tip on raising it) if the count comes back smaller than you expected.
