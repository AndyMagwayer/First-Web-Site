# First-Web-Site


## Check the document language separately from typography

[start_kit/index.html](start_kit/index.html) declares the page language as English even though the visible navigation and banner heading use Russian. A browser can render the fonts while still announcing the page in an unexpected language. In a Russian adaptation set the document language to `ru` and check the accessibility tree; tag other-language passages individually when appropriate.
