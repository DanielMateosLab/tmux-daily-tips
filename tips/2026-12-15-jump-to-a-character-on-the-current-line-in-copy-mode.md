# Jump to a character on the current line in copy mode

In copy mode with vi keys, `f` followed by a character moves the cursor forward to that character on the current line. `F` searches backward, `t` and `T` stop one character short of the target, and `;` and `,` repeat the last jump forward or backward.

| Key | Action |
|-----|--------|
| `f{char}` | Jump forward to `{char}` |
| `F{char}` | Jump backward to `{char}` |
| `t{char}` | Jump forward, stopping just before `{char}` |
| `T{char}` | Jump backward, stopping just after `{char}` |
| `;` | Repeat the last jump in the same direction |
| `,` | Repeat the last jump in the opposite direction |

These motions need vi keys in copy mode. Add this to `~/.tmux.conf` if you do not already have it:

```
set -g mode-keys vi
```

Then reload the config with `prefix` + `:` and `source-file ~/.tmux.conf`, or restart tmux.

## Example

A build log has this line on screen:

```
make: *** [Makefile:42: build] Error 2
```

Press `prefix` + `[` to enter copy mode, move the cursor to the start of the line with `0`, then press `f` and `]`. The cursor lands on the closing bracket after `build`. Press `;` to jump to the next `]` on that line, or `,` to go back to the previous one.

To select from the cursor to a target character, combine a jump with a selection. Press `v` to start a selection, then `t)` to extend it up to the next `)`. Press `y` to copy the selection into a paste buffer.

## Why it helps

Word motions like `w` and `e` skip over punctuation, which makes them awkward in shell output, paths, and log lines. A single-character jump reaches an exact symbol in two keystrokes, and it never leaves the current line.
