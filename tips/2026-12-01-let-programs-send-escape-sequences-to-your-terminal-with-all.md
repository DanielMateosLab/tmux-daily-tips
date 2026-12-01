# Let programs send escape sequences to your terminal with allow-passthrough

By default, tmux swallows escape sequences that programs emit, so a notification or image never reaches the terminal emulator. Setting `allow-passthrough` lets a program wrap its sequence in a tmux DCS envelope, and tmux forwards it to the outer terminal. This needs tmux 3.3 or later.

Add this to `~/.tmux.conf`:

```
set -g allow-passthrough on
```

The option takes three values. `off` blocks everything, which is the default. `on` forwards sequences only from panes that are visible in a window. `all` also forwards from hidden panes.

The envelope starts with `ESC P tmux;`, doubles every `ESC` inside the payload, and ends with `ESC \`. A shell can build it with `printf`. This command makes iTerm2 post a notification, which works in terminals that support OSC 9:

```
printf '\033Ptmux;\033\033]9;Build finished\007\033\\'
```

Run it inside a pane, and the notification reaches iTerm2 even though the pane sits inside tmux. Without `allow-passthrough on`, the same command prints nothing visible.

Passthrough also carries sequences that tools use for inline images, such as the iTerm2 and Kitty image protocols. Enable it only for sessions where you trust the programs running inside them, because any program in a pane can then write to your outer terminal.
