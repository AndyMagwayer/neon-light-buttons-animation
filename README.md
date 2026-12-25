# neon-light-buttons-animation

Open [index.html](index.html) for the standalone CSS demo.

## Preserve the order of the four motion paths

The four `.box` siblings in [index.html](index.html) are assigned `box1` through `box4` keyframes in [main.css](main.css) using `nth-child`. Paths are coordinated: at one loop boundary box1 arrives at box4's starting point, box4 at box3's, box3 at box2's, and box2 at box1's. Adding a fifth sibling without a new path leaves the synchronized pattern incomplete. Check the boundary after changing any keyframe.
