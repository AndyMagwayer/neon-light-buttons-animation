# Animated cube loader

Open [index.html](index.html) for the standalone browser demo. Styles: [main.css](main.css).

## Check reduced-motion presentation

The four box animations use `infinite` and the CSS contains no `prefers-reduced-motion` rule. In an application that respects a user's motion preference, provide a stationary equivalent, e.g. disable the four animation assignments under a reduced-motion query and retain a readable loading indication. Validate with the preference enabled rather than only shortening `--duration`.
