# Pick a tmux shortcut for dividing a window into quarters without manual splits

The `select-layout tiled` preset places every pane in a near-equal grid, so four panes always come out as a 2×2 square. Bind it to a key and you can reshape any window into quarters in one press, no matter how many splits got you there.

## The command

```
tmux select-layout tiled
```

Inside a session, the prefix key plus `:` opens the command prompt, and typing the same command runs it on the current window.

## Why it helps

Manual splits drift. After a `split-window -h` followed by two `split-window -v` calls, the panes are uneven and the resize work takes longer than the task. `tiled` discards those sizes and arranges every pane evenly, which gives a clean quarter-screen view for logs, watchers, or a shell grid.

The layout applies to the current window only, and it reorders panes by their index, so pane 0 stays in the top-left corner.

## Bind it to a key

Add this line to `~/.tmux.conf`, then reload with `prefix` + `r` if you have bound that, or run `tmux source-file ~/.tmux.conf`:

```
bind-key T select-layout tiled
```

Now `prefix` + `T` (capital T) tiles the window instantly.

## Example

Start with three panes in an uneven stack: one wide pane on top and two narrow panes below. Press `prefix` + `T`, and the three panes rearrange into an even grid. Add a fourth pane with `split-window`, press `prefix` + `T` again, and the four panes sit in a 2×2 square.
