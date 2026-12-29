# Choose a tmux pane's border colour with pane-border-style

The existing tips already cover arrows-based active-pane marking and pane border lines, but not the colour of the border itself. Setting `pane-border-style` and `pane-active-border-style` lets you tell panes apart at a glance without changing their contents.

## Command

```
tmux set -g pane-border-style "fg=colour240"
tmux set -g pane-active-border-style "fg=colour208,bold"
```

Use `-g` to apply to every window, or omit it to set the option for the current window only.

## Explanation

- `pane-border-style` styles every inactive border.
- `pane-active-border-style` styles the border of the pane that has focus.
- Both accept the usual style syntax: `fg=`, `bg=`, `bold`, `dim`, `reverse`, and so on.
- Colours can be named (`red`, `brightblue`), indexed (`colour208`), or hex (`#ff8800`) when the terminal supports true colour.

Changes take effect immediately, so you can try different values in a live session.

## Example

Put this in `~/.tmux.conf` to make the active pane's border stand out in orange while the others stay grey:

```
set -g pane-border-style "fg=colour240"
set -g pane-active-border-style "fg=colour208,bold"
```

Then reload with:

```
tmux source-file ~/.tmux.conf
```
