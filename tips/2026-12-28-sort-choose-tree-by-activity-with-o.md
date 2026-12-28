# Sort choose-tree by activity with `-O`

Run `choose-tree -O time` to list sessions with the most recently active one first. The `-O` flag sets the sort order: `index`, `name`, or `time`. Add `-r` to reverse it. This needs tmux 3.2 or later (check with `tmux -V`).

Pressing `prefix + s` opens the tree in its default order, which usually means creation order. A session running a long build or a log tail can sit at the bottom for hours. Sorting by `time` moves whatever you touched last to the top, so you can return to it in one keystroke.

Bind a key that always opens the session tree sorted by activity:

```tmux
bind-key T choose-tree -s -O time
```

Add this line to `~/.tmux.conf` and reload with `tmux source-file ~/.tmux.conf`. Then press `prefix + T`, move the cursor to the session you need, and press `Enter` to switch. For windows instead of sessions, swap `-s` for `-w`:

```tmux
bind-key W choose-tree -w -O time
```

To see the oldest-touched session first, which helps when hunting for stale sessions to clean up, add `-r`:

```tmux
bind-key C choose-tree -s -O time -r
```

Inside the tree, `f` still filters the list and `x` still kills the highlighted item, so the sort order works alongside the rest of the tree's controls.
