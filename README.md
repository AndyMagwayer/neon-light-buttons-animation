# neon-light-buttons-animation

## Why cube faces need a common size

The depth placement in [main.css](main.css) uses expressions such as `calc(var(--size) / 2)` for a face. If you resize the cube in a reuse, change the shared size rather than individual face widths; otherwise the offset can remain tuned to the old geometry.
