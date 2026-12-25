# First-Web-Site

## Check the loaded font family

The Google Fonts request in [start_kit/index.html](start_kit/index.html) asks for Montserrat, but [style.css](start_kit/style.css) names `Monserrat` on `body`. Those spellings differ; the banner title intentionally uses Playfair Display separately. Inspect the rendered font on a body paragraph rather than assuming a successful network request means the font is applied. Match the family name to the imported spelling when adapting the template.
