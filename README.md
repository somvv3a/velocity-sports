# Velocity Sports — storefront (HTML + CSS + Bootstrap)

A frontend-only sportswear and sports-shoe store page. No JavaScript and no backend:
this was the constraint on the project. Everything is static HTML and CSS.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole page: header, hero, category strip, product grid, services, size guide, footer. |
| `style.css` | All custom styling. Colours, type, cards, tables and the responsive rules live here. |
| `bootstrap.min.css` | Bootstrap 5.3.3, kept locally so the page works offline and without a CDN. |
| `README.md` | This file. |

## Run it

Open `index.html` in any browser. Nothing to install, no build step. Keep the four files
in the same folder so the two stylesheets are found.

To publish it, upload the folder to any static host (GitHub Pages, Netlify, Cloudflare Pages)
or drop the files into `public_html` on normal hosting.

## What is on the page

- Announcement bar and a sticky header with logo, navigation, search and bag icons.
- Hero with the headline, two buttons and the featured shoe.
- Four category tiles: Running, Training, Lifestyle, Accessories.
- Eight product cards with category, name, price, sale price where relevant, and an
  "Add to bag" button.
- Service strip: shipping, returns, checkout, support.
- Size guide: one table for apparel, one for footwear, plus how-to-measure notes.
- Footer with shop links, help links, contact and social links.

## Editing it

- **Products and prices:** copy one `<article class="product-card">` block inside the grid
  and change the category, name, prices and the icon. Prices are plain text in
  `<span class="now">`.
- **Colours:** the whole palette is CSS variables at the top of `style.css`
  (`--ink`, `--accent`, `--volt`, `--sand`). Change them there and the page follows.
- **Product images:** each card currently shows a line-art icon drawn inline as SVG so the
  page needs no image files. Replace the `<svg>` with `<img src="images/your-photo.jpg"
  alt="...">` when you have photos.
- **Navigation and footer links** point to the page's own sections (`#new`, `#shop`,
  `#size-guide`). Point them at real pages when the store has more than one.

## Notes and limits

- The "Add to bag" buttons are visual only. A working cart needs JavaScript or a backend,
  which this project deliberately does not include.
- The mobile navigation does not collapse into a burger menu, because the Bootstrap
  collapse needs `bootstrap.bundle.js`. On phones the links scroll sideways instead.
- Brand name, products, prices, email and social links are placeholders. The footer says so.
