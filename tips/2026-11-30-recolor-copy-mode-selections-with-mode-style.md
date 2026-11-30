# Recolor copy-mode selections with `mode-style`

Set `mode-style` to change the highlight colors tmux uses in copy mode, so selected text stands out on your terminal theme instead of the default yellow block.

```
tmux set -g mode-style "bg=colour236,fg=colour214,bold"
```

Copy mode draws the text you select in the `mode-style` colors. The same style also highlights the current line in `choose-tree`, `choose-buffer`, and `choose-client`. The default is yellow background with black text, which clashes with many color schemes. The style string takes `fg`, `bg`, and attributes like `bold`, `underscore`, or `reverse`, and it accepts `colourN` or `#rrggbb` values.

To try a value without editing your config, run it from the command prompt with `prefix :`, then confirm with `show -g mode-style`. Once it looks right, add the same line to `~/.tmux.conf` and reload with `prefix` then `:source-file ~/.tmux.conf`.

For example, to make selections read as reverse video so they match any theme:

```
tmux set -g mode-style "reverse"
```

Enter copy mode with `prefix [`, press `v` to start a selection, and the highlight now uses your chosen colors.
