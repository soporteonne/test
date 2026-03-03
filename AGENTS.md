# AGENTS.md

## Cursor Cloud specific instructions

This is a plain static website (HTML, CSS, vanilla JS) with no build system, no package manager, and no dependencies. There is no `package.json`, `Dockerfile`, or any other dependency manifest.

### Running the site

Serve the site locally with any static HTTP server. The simplest option:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080` in a browser.

### Key notes

- All CSS and JS for the main page (`index.html`) are **inline**. The separate `styles.css` and `script.js` files are not linked from `index.html` and appear to be from an alternate theme/version.
- External resources (Google Fonts, Unsplash images) require internet access.
- The contact form has no backend handler; it only has client-side JS (inline in `index.html`).
- The `CNAME` file configures GitHub Pages deployment to `www.masaes.com`.
- No linting, testing, or build tools are configured in this repository.
