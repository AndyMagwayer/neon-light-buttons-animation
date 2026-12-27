# neon-light-buttons-animation

Open [index.html](index.html) for the standalone CSS demo.

## Keep prefixed and unprefixed animation rules aligned

[main.css](main.css) defines both `@-webkit-keyframes` and standard `@keyframes` for the four cube paths, along with prefixed and unprefixed animation declarations on the box selectors. If editing a path or easing, update corresponding variants consistently or intentionally remove obsolete compatibility rules after testing target browsers. Otherwise one browser can retain an earlier movement pattern.
