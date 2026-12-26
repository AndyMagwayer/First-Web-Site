# First-Web-Site

## Separate footer font size from weight

In [start_kit/style.css](start_kit/style.css), `.footer .bottom .item .link` contains `font-weight: 14px` followed by `font-weight: 600`. The first declaration is invalid because pixel lengths cannot set weight; the second sets weight, not size. Inspect computed `font-size` on a bottom footer link before changing the global font. Use `font-size: 14px` if matching the 14px top footer links is intended.
