# Brew Café V2.1

Source update for Teerawutq/brew-cafe, based on the existing main-branch index.html, style.css and app.js retrieved on 2026-11-27.

- 12 distinct 640 × 640 WebP beverage images, stored locally in assets/drinks.
- Locally hosted Noto Sans Thai regular and bold, with the SIL Open Font License in assets/fonts/OFL.txt.
- Thai cart heading uses the Thai font with sufficient line height; mobile cards wrap long names and preserve readable descriptions and touch targets.
- Existing product IDs, prices, categories and brew-v2 cart storage key are preserved.
- Search, filters, cart and simulated checkout remain frontend demo features.

## Preview

Serve this folder with any static web server, for example `python3 -m http.server 8000`, then open http://localhost:8000.

## Update the existing website

Copy index.html, style.css, app.js and the entire assets folder into the root of the existing repository, retaining coffee.jpg. Keep the same GitHub Pages configuration and website URL. This source package does not publish or update GitHub automatically.

## Image provenance

The 12 beverage photos are AI-generated menu illustrations, created with the built-in image generation tool for this fictional portfolio café. They are not photos of products from a real café. Each image shows the drink named in its filename; prompts are recorded in ASSET-PROMPTS.json.

The original coffee.jpg remains in use for the hero and story sections.

## Validation

Verified in headless Chrome at widths 320, 375, 390, 430, 650, 768, 1024 and 1440 pixels. All 12 images decode successfully, have distinct URLs and are at least 640 pixels wide; Thai font loads; no horizontal page overflow or overflowing product titles. Search, category filters, cart arithmetic, quantity controls, reload persistence, simulated checkout and mobile navigation pass. No JavaScript page errors. Detailed results: VALIDATION.json.

These are browser viewport tests, not a physical iPhone/Safari test. A screenshot from the affected phone would help confirm the original device-specific text issue.
