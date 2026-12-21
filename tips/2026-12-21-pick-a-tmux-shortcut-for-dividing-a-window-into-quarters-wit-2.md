# Pick a tmux shortcut for dividing a window into quarters with select-layout tiled

Running `select-layout tiled` arranges every pane in a window into an even grid. Two panes sit side by side, three or four form a row and a second row, and so on, with each pane getting roughly the same width and height. Pane splits happen in one command instead of a chain of `split-window` calls, and the grid stays balanced as you add more panes.

Bind it to a key so you can rebalance a messy window without thinking about pane sizes:

```tmux
bind T select-layout tiled
```

Add that line to `~/.tmux.conf`, then run `tmux source-file ~/.tmux.conf` or press `prefix` + `:` and enter `source-file ~/.tmux.conf`.

Here is a practical sequence. Start with a single window, split it a few times with `prefix` + `%` and `prefix` + `"`, then press `prefix` + `T`. Every pane rearranges into a grid of equal cells. Press `prefix` + `T` again after adding or closing panes to restore the balance.

`select-layout tiled` keeps the pane count and the order of the panes. It only changes their geometry. If you want a specific preset rather than the even grid, `select-layout even-horizontal`, `even-vertical`, `main-horizontal` and `main-vertical` are the other built-in options.
