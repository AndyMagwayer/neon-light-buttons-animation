# neon-light-buttons-animation

Source: [index.html](index.html).

## Compare parallel and perspective projection

[main.css](main.css) rotates `.boxes` in X and Z and preserves the 3D faces, but declares neither a `perspective` property nor a `perspective()` transform. The original view is a parallel projection. For a derivative, compare the same frozen cube arrangement with explicit perspective on a separate enclosing stage; do not change the individual face offsets to compensate for camera foreshortening.
