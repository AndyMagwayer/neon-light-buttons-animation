# neon-light-buttons-animation

## Separate a face offset from the group tilt

[main.css](main.css) uses a group transform combining X and Z rotation, while the individual face transform uses `--rotateY`, `--rotateX` and `--translateZ`. If a face appears detached but the overall viewpoint looks right, inspect its `--translateZ` rule before changing the group tilt.
