# First-Web-Site

## Keep footer link rows usable when labels grow

In [style.css](start_kit/style.css), `.footer .top` uses seven links with 60px gaps, while `.footer .bottom .item` gives each of its four items 60px horizontal padding. Both rows are non-wrapping flex containers. Test the footer independently after changing translations or zoom; if labels collide or overflow, permit wrapping and reduce the per-item padding rather than shrinking all footer text.
