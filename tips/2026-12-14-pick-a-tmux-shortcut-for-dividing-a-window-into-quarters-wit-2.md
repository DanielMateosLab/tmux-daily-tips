# Pick a tmux shortcut for dividing a window into quarters with select-layout tiled

Running `select-layout tiled` arranges every pane in a window into an even grid, which gives a quarter-window split when you have four panes. Bind it to a key so you can reach it without typing the full command.

## The command

```
tmux select-layout tiled
```

`tiled` is one of tmux's preset layouts. It sizes all panes as equally as the window allows, filling rows first. With four panes, you get a 2x2 grid.

## A keybinding

Add this to `~/.tmux.conf`:

```
bind-key T select-layout tiled
```

Then reload with `tmux source-file ~/.tmux.conf`, or with the `prefix` followed by `r` if you bound that already. Press `prefix` then `T` to tile the current window.

## Example

Start with four panes in one window, split unevenly by a mix of horizontal and vertical splits. Press `prefix` then `T`, and tmux rearranges them into a 2x2 grid with equal widths and heights. Press it again on a different number of panes, such as three, and tmux produces one tall pane on the left with two stacked on the right, which is the tiled arrangement for three.

Use `prefix` then `Space` to cycle through the other preset layouts if `tiled` is not the shape you want.
