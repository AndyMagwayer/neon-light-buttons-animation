# neon-light-buttons-animation

## How the four paths are assigned

[main.css](main.css) assigns `box1` through `box4` via `.box:nth-child(1)` through `(4)`, with the shared duration controlled by `--duration`. Inserting a fifth sibling will not give it a path automatically. Add an explicit rule when extending the sequence rather than changing the timing for all boxes.
