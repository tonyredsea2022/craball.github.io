## Cursor Cloud specific instructions

This is a static HTML website (JINTAN FRESH CRABS / craball.github.io) with no build system, package manager, or dependencies.

### Running the dev server

Serve the site locally with Python's built-in HTTP server:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000/` in a browser.

### Pages

- `index.html` — Home/landing page
- `contact.html` — Contact page with form
- `watchmore.html` — Photo gallery page

### Known issues

- CSS files referenced in HTML (`style.css`, `contact.css`, `watchmore.css`) are missing from the repo; pages render unstyled.
- `watchmore.html` references images under `image/` subdirectory, but images exist at the repo root level — gallery images appear broken.
- Chinese text on the home page may display as mojibake because `index.html` lacks a `<meta charset="UTF-8">` declaration.

### Lint / Test / Build

There are no linters, test frameworks, or build tools configured. Validation is manual (open pages in browser and verify navigation/content).
