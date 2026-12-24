# First-Web-Site

## Check border-box sizing in the navigation

The reset in [start_kit/style.css](start_kit/style.css) uses `border-style: border-box`, which is not a valid border style. The menu sets each of four items to 25% width plus 15px padding and borders. Inspect their computed box widths before diagnosing navigation overflow; use `box-sizing: border-box` if the declared width should include the padding and border.
