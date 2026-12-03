# Accept a single keypress in command-prompt with -1

`command-prompt -1` closes the prompt as soon as you press one key, so you can answer yes/no questions without pressing Enter.

## Command

```
command-prompt -1 -p "prompt text" "template"
```

## Explanation

A normal `command-prompt` waits for a full line ended by Enter. With `-1`, tmux takes the first key you press, substitutes it for `%1` in the template, and runs the template immediately. Pressing Escape cancels without running anything. Other keys are passed through too, so the template should check for the key you expect.

## Example

Add this to `~/.tmux.conf`:

```
bind X command-prompt -1 -p "Kill this window? (y/n)" "if-shell -F '#{==:%1,y}' 'kill-window'"
```

After you press `prefix` then `X`, tmux shows the question in the status bar. Pressing `y` turns the format into `#{==:y,y}`, which expands to `1`, so `kill-window` runs. Any other key expands to `0` and nothing happens.

Reload the config with `tmux source-file ~/.tmux.conf` to pick up the binding. To confirm the binding exists, run `tmux list-keys | grep command-prompt`.
