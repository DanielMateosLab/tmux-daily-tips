# Remove the gap between window tabs with `window-status-separator`

The gap between window tabs in the status bar is controlled by `window-status-separator`. Its default is a single space. Set it to an empty string and the tabs sit flush against each other.

## Command

```
set -g window-status-separator ""
```

## Explanation

tmux draws the separator between each window entry in the status bar. The default is a space, which adds visual breathing room but also wastes width when you have many windows. Setting it to an empty string removes the gap entirely.

Pair it with explicit padding in `window-status-format` and `window-status-current-format` so each tab stays readable without the spacer. Without padding, flush tabs can blur together.

To make it permanent, add the lines to `~/.tmux.conf` and reload:

```
set -g window-status-separator ""
set -g window-status-format " #I:#W "
set -g window-status-current-format "#[bold] #I:#W #[nobold]"
```

Then reload with:

```
tmux source-file ~/.tmux.conf
```

## Example

With the default separator, a status bar with three windows looks like:

```
 1:bash   2:vim   3:logs
```

With the separator removed and padded formats:

```
 1:bash  2:vim  3:logs
```

Each tab keeps its own spaces, so the separation comes from the format strings instead of a separate gap character.
