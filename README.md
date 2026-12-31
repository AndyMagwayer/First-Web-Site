# First-Web-Site

## Reserve enough vertical space for the hero actions

The `.hero .buttons` rule in [start_kit/style.css](start_kit/style.css) adds 580px of top padding and 150px of bottom padding, independent of viewport height. On a short desktop screen, the wine-list and tasting actions may be below the opening view. Inspect the buttons at the same width but different viewport heights before changing the background crop; consider a viewport-aware flex layout if the actions should remain immediately accessible.
