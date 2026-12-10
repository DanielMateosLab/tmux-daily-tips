# Pick a tmux shortcut for dividing a window into quarters with select-layout tiled

Not every tiled layout needs to be a grid. For a quick 2x2 split of four panes, `select-layout tiled` arranges any number of panes evenly, and `select-layout even-*` only covers one direction. This tip covers the `tiled` preset's behavior with exactly four panes and how to bind it to a key.

## The command

```
tmux select-layout tiled
```

Inside tmux, the default prefix is `Ctrl-b`, and the built-in shortcut is `Ctrl-b` then `Space`, which cycles through presets. Calling `tiled` directly skips the cycle and jumps straight to the grid.

## Why it helps

With four panes, `tiled` produces a 2x2 grid with equal widths and heights. The layout cycle makes you press `Space` up to four times to reach it, and you have to watch the layout name in the status bar to know where you are. A dedicated binding removes the guessing.

## Binding it to a key

Add this to `~/.tmux.conf`:

```
bind-key T select-layout tiled
```

Then reload with `tmux source-file ~/.tmux.conf`, or press `Ctrl-b` then `:` and run `source-file ~/.tmux.conf`.

## Example

Open a window and split it three times so it holds four panes, with whatever sizes the splits left behind. Press `Ctrl-b` then `T`. The four panes snap into a 2x2 grid, each taking an equal quarter of the window.

Run it from the command line to check the result without a binding:

```
tmux select-layout -t mysession:mywindow tiled
```
