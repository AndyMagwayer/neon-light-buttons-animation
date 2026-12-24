# neon-light-buttons-animation

Open [index.html](index.html) for the standalone CSS demo.

## Separate the loader footprint from its placement

[`main.css`](main.css) sets the group dimensions to three by two times `--size`, but the body uses fixed `padding: 200px`. When embedding this small spinner in a dialog, inspect the body padding separately from the animated geometry; it can consume more space than the loader. Test a compact preview without the outer padding before reducing cube dimensions.
