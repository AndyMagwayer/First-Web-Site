# First-Web-Site

## Keep row-end dividers independent of item count

[start_kit/style.css](start_kit/style.css) removes the right border from the fourth navigation item and separately from the fourth lower-footer item using `:nth-child(4)`. This works for the current four-item rows, but adding or removing an item can put the border exception in the middle. When extending either row, test a three- and five-item fixture; use the actual final item rather than its current numeric position.
