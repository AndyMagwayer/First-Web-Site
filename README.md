# First-Web-Site

## Measure the banner separately from the navigation

The `.container` in [start_kit/style.css](start_kit/style.css) has a fixed width of 1110px, and `.banner .block .text` fixes the paragraph at 733px. At narrow widths, both boxes may overflow even after correcting the navigation's box sizing. Inspect their bounding widths independently, then use a fluid max-width and horizontal gutters for each when adapting the page.
