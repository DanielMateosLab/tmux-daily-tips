# Pick a tmux shortcut for dividing a window into quarters with select-layout tiled

Two `select-layout` presets are not the only way to get an even grid. `tiled` arranges every pane of the window into a near-square grid, so four panes become a 2×2 layout and six become 3×2, with no manual resizing.

Run `prefix` then `:` to open the command prompt, then type:

```
select-layout tiled
```

Or bind it to a key in your config so one keystroke reflows the window:

```
bind T select-layout tiled
```

After `split-window` calls that leave the panes uneven, press `prefix` then `T` and every pane snaps back to an equal grid.

Example: start with a window holding three panes stacked in a column, each a different height. Press `prefix` then `T`, and tmux rearranges the three panes into a near-square grid with equal cells. Running `prefix` then `Space` cycles through the other presets if you want a different arrangement instead.

`tiled` and the even presets differ in how they pick rows and columns. `even-horizontal` and `even-vertical` keep every pane in one row or one column, while `tiled` fills a grid, so use `tiled` when you want a dashboard-style view of many panes at once.
