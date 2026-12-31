# neon-light-buttons-animation

Open [index.html](index.html) to inspect the browser exercise.

## Check added faces against the original partial cube

Each `.box` in [index.html](index.html) has four child divs, but the first three are placed as visible faces while child four is displaced to the lower Z plane in [main.css](main.css). There are no explicit rear, left or bottom cube faces. When changing the group camera angle, compare the far side before assuming a visual gap is an animation fault. A true closed cube would need additional explicitly positioned faces; the present loader is a view-specific construction.
