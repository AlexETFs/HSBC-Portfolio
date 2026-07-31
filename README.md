# HSBC-Portfolio

Personal portfolio for **Alex Fandino** — a single-page case study of a
13-month economics placement at HSBC Global Investment Research
(European Economics, Jun 2025 – Jul 2026).

Built from the "Placement Portfolio" design handoff as a static site:
plain HTML + CSS, no build step and no backend.

## Structure

```
index.html     — the full single-page site
styles.css     — design tokens + component styles (responsive)
assets/        — images (web-optimised)
```

## Running locally

It is fully static — open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploying

Upload the repository contents (`index.html`, `styles.css`, `assets/`) to any
static host (Here.now, GitHub Pages, Netlify, etc.). No configuration required.

## Notes

All figures and publication material shown are illustrative and contain no
confidential HSBC forecasts. Views are the author's own.
