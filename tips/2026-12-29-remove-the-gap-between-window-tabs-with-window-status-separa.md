# Remove the Gap Between Window Tabs with `window-status-separator`

**Option:** `window-status-separator`

tmux puts a single space between each window entry in the status bar. Set this option to an empty string for tabs that sit flush against each other, or to a custom character for dividers. The option only controls what appears between entries, so you can pair it with `window-status-format` to control the padding around each tab.

## Example

Set it at runtime to test:

```
tmux set -g window-status-separator ""
```

Or make it permanent in `~/.tmux.conf`, with padding inside each tab so the tabs stay readable without the default space:

```
set -g window-status-separator ""
set -g window-status-format " #I:#W "
set -g window-status-current-format "#[bold,fg=colour16,bg=colour39] #I:#W #[default]"
```

To use a visible divider instead of a blank gap:

```
set -g window-status-separator "│"
```

Then reload the config:

```
tmux source-file ~/.tmux.conf
```

Set the option to `" "` (a single space) to restore the default spacing.
