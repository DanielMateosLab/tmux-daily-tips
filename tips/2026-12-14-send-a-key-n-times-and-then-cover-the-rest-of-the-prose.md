# Send a key N times and then cover the rest of the prose

Pick a tmux tip not covered by the existing list. Several existing tips cover `send-keys -N` repeat counts, so this one stays away from them. Its topic is `copy-mode -e`, which exits copy mode automatically when the pane scrolls back to the bottom.

Use `-e` on `copy-mode` to enter copy mode and have it leave on its own once you scroll back to the live output. This saves a keystroke when you only want to peek at older output and return.

```
tmux copy-mode -e
```

Bind it to a key so you can trigger it from the prefix:

```
bind-key u copy-mode -e
```

With that binding, pressing `prefix` then `u` drops you into copy mode. Scroll up with the mouse or `PageUp`, read what you need, then scroll back down. When the view reaches the bottom, tmux exits copy mode without another keypress.

Example workflow:

```
tmux new-session -d -s build
tmux send-keys -t build 'make test 2>&1' Enter
tmux copy-mode -e -t build
```

The last command enters copy mode on the `build` session, so you can page through test output. Scrolling to the bottom returns the pane to normal input.

Combine it with a shorter history limit if you want older output discarded sooner, or leave the default to keep more scrollback available for inspection.
