# Pick a tmux shortcut for dividing a window into quarters

Not enough tips with this topic yet, so here is a single-keypress way to build a 2×2 grid from one pane.

## The command

```
select-layout tiled
```

Bind it to a key in your config:

```
bind T select-layout tiled
```

## Explanation

`select-layout tiled` rearranges every pane in the current window into an evenly sized grid. With four panes it produces a 2×2 layout, which is the "quarters" split. With other counts it keeps the rows and columns as even as it can.

It only rearranges existing panes. It does not create new ones, so split first and then tile:

- `prefix %` and `prefix "` create the splits.
- `prefix T` (the binding above) evens them out into a grid.

Because it is a layout preset, you can undo the change by cycling with `prefix Space` or by running `select-layout` with another preset.

## Example

Start with one pane and build a quarter-grid:

1. Press `prefix %` to split left and right.
2. Press `prefix "` twice to add two more panes below.
3. Press `prefix T` to tile all four into a 2×2 grid.

To tile without the binding, run it from the command prompt:

```
prefix : select-layout tiled
```
