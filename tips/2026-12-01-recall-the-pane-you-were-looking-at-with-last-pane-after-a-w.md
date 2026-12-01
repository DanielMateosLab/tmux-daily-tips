# Recall the pane you were looking at with last-pane after a window switch

Here's the answer: `prefix + ;` toggles back to the pane you had active before the current one, which is handy after you jump away to check something and want to return.

The default binding is `last-pane`, which many people use only inside a single window. You can also use it to bounce between panes in the same window without remembering their numbers or directions.

Example: you're editing in pane 0 and switch to pane 2 to read logs. Press `prefix + ;` to return to pane 0. Press it again to go back to pane 2. Repeat as needed.

Related commands:

```
tmux last-pane
tmux last-pane -Z
```

The `-Z` flag keeps the window zoomed when you switch, so a zoomed pane stays full screen.
