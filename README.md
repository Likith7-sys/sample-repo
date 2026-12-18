# Liikith D Huligowda — Resume Website

A lightweight, single-page resume website built with semantic HTML, CSS, and a small inline print action. The content is intentionally limited to details visible in the supplied LinkedIn profile snapshot.

## Local preview

No build tools or dependencies are required.

1. Clone or download this repository.
2. Open `index.html` in a modern browser.

For a local HTTP preview, run `python -m http.server 8000` from the repository root and visit `http://localhost:8000`.

## Update profile content

Edit `index.html`. Keep professional claims, dates, skills, project outcomes, and contact information tied to a source that the profile owner has approved for public display. Do not add private contact details without explicit approval.

## Print or save as PDF

Use the **Download / Print Resume** button. It opens the browser print dialog; choose a printer or “Save as PDF”. The print stylesheet hides navigation and controls and uses a white page background.

## GitHub Pages deployment

The workflow in `.github/workflows/pages.yml` deploys the repository root to GitHub Pages on pushes to `main`. It also requests Pages enablement through the official configure-pages action. Check the Actions tab for the deployment result and the repository's **Settings → Pages** for the published URL.

## Accessibility and maintenance

- Semantic landmarks and heading hierarchy
- Skip link, keyboard-visible focus, descriptive link text, and labelled navigation
- Responsive layout and reduced-motion support
- No external runtime dependencies, backend, analytics, or API keys
