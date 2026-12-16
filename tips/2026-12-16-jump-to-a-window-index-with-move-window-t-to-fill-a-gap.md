# Jump to a window index with move-window -t to fill a gap

Run `move-window -t <index>` from the command prompt or a key binding to move the current window to an exact index.

## Why it's useful

tmux numbers windows in the order you create them, so closing a window leaves a gap. `move-window -r` renumbers everything, but that shifts every window and breaks muscle memory. `move-window -t` moves only the window you choose, so you can slot a window into a specific index.

## Example

To move the current window to index 3:

```
move-window -t 3
```

If index 3 is already taken, tmux refuses unless you add `-k` (kill the existing window at that index) or pick another index.

To bind this to a key that prompts for the index:

```
bind M command-prompt -p "move window to index:" "move-window -t '%%'"
```

Press `prefix M`, type `3`, and press Enter. The window moves to index 3.

To move a window from another session into a specific index in the current session, use `move-window -s <session>:<window> -t <index>`:

```
move-window -s work:2 -t 1
```

This moves window 2 from the `work` session into index 1 of the current session.
