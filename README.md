# Northline Supply — final project

A responsive, mobile-first product catalog built with plain HTML and CSS, with a small amount of JavaScript for the category filters. The visual style is a modern editorial look: warm light palette, charcoal ink, orange accent, large headings, rounded image-first cards and a matching dark mode.

## How to view it

Open `index.html` directly in a modern browser. No build step, packages or internet connection are needed. The photographs are local copies of product and lifestyle photos collected for this project, stored in `images/`. Each product uses a photo that matches its name, with a 330px card file and a larger candidate for high-density screens.

To preview over a local server:

```
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Breakpoints and why

All breakpoints are `min-width` queries and the base styles are the phone layout.

- **640px** — the filter buttons stop stacking under the Filters summary and sit on one row. At narrower widths the buttons need the full line; at 640px there is room for the whole group.
- **900px** — the page becomes two columns: a 16rem featured rail and the product area. This comes from the content: the featured card needs a real column, and stacking it above eight products wastes vertical space on a tablet-sized screen. The hero's wide `<source>` also starts here because a landscape crop only makes sense with this much width.
- **1200px** — the minimum product-track token grows from 16rem to 18rem, so the grid keeps generous cards instead of adding a fifth narrow column inside the 75rem container.

The card's internal layout does **not** use width media queries. It uses `@container product-slot` on a wrapper so the same component works in the narrow rail, the product grid and the wide promo band.

## Notes

- Interactive controls are at least 44x44px with 8px gaps and `touch-action: manipulation`.
- Focus is shown only with `:focus-visible`.
- Light and dark palettes come from `:root` tokens and `@media (prefers-color-scheme: dark)`.
- Screenshots at 360px, 768px and 1440px are in `screenshots/`.
- The written report is `Final_Project_Report.docx`.
- The only JavaScript is a short progressive-enhancement block for the filters and Add feedback (cart count and a brief "Added" state). There is no framework. The cart and filter icons are inline SVG, and all other motion is CSS with a `prefers-reduced-motion` fallback.
- The hero is art-directed: a portrait bag photo below 600px, a rucksack photo from 600px and a wide hiking landscape from 900px.
