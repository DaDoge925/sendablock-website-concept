# SendABlock landing page

A responsive static landing page based on the selected Figma design. It uses semantic HTML, CSS, and a small JavaScript file for the mobile navigation; there is no build step or package dependency.

Open `index.html` directly or serve the project root with any static web server. Figma artwork and the webfonts used by the page are stored locally under `assets/`.

The selected Figma page has no mobile frame, so smaller layouts are adapted from the desktop design. The warning copy uses a contrast-adjusted red, and the Sky Block wordmark falls back to Anton SC because the referenced Minecraft Ten font was not supplied.

## Files

- `index.html` — page structure and content
- `styles.css` — Figma-derived design tokens, desktop styles, and responsive layouts
- `script.js` — accessible mobile menu behavior
- `assets/` — local illustrations, SVGs, and fonts