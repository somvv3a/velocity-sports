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
- **Product images:** each card shows a real photo from `assets/products/` (`<img>` with
  `srcset`, `sizes` and a blur-up placeholder). To swap one, drop a new square WebP in
  `assets/products/` under the same name, or point the `<img>` at your own file.
- **Navigation and footer links** point to the page's own sections (`#new`, `#shop`,
  `#size-guide`). Point them at real pages when the store has more than one.

## Notes and limits

- The "Add to bag" buttons are visual only. A working cart needs JavaScript or a backend,
  which this project deliberately does not include.
- The mobile navigation does not collapse into a burger menu, because the Bootstrap
  collapse needs `bootstrap.bundle.js`. On phones the links scroll sideways instead.
- Brand name, products, prices, email and social links are placeholders. The footer says so.

## Product photos

All 23 cards use real product photos, stored in `assets/products/` as WebP
(`<name>-900.webp` for desktop/retina, `<name>-450.webp` for phones). Nothing is hotlinked:
every image is served from this project, so the page works offline and on any host.

Every photo is cut out and placed on a pure white square, then scaled so the product's
longest side is 69% of the frame. That one rule is what makes the grid read as a single
shoot: same background, same margin, same weight card to card. Cards show a 4:3 crop of the
square, so the product always sits inside the visible band. Each card also carries a tiny
inline blur-up placeholder (a ~200-byte WebP data URI in the `style` attribute) while the
full file loads. `srcset` + `sizes` pick the 450px file on phones and the 900px file on
desktop. Files are 2-15 KB each, so the whole grid stays under 400 KB.

Source photos (free for commercial use, no attribution required, credited here anyway):

| Card | Source |
| --- | --- |
| Aero Runner | Unsplash — https://images.unsplash.com/photo-1637437757614-6491c8e915b5 |
| Court Low | Unsplash — https://images.unsplash.com/photo-1600185365778-7875a359b924 |
| Dry Hoodie | Pexels — https://images.pexels.com/photos/6786666/pexels-photo-6786666.jpeg |
| Mesh Tee | Unsplash — https://images.unsplash.com/photo-1651761179569-4ba2aa054997 |
| Pro Shorts | Pexels — https://images.pexels.com/photos/39457661/pexels-photo-39457661/free-photo-of-red-casual-shorts-on-white-background-fashion-shoot.jpeg |
| Field Cap | Unsplash — https://images.unsplash.com/photo-1691256676359-20e5c6d4bc92 |
| Gym Backpack 24L | Unsplash — https://images.unsplash.com/photo-1596273501583-5bdb2c7220d9 |
| Grip Trainer | Unsplash — https://images.unsplash.com/photo-1710643301117-4d738aeb1e69 |
| Adidas Runner | Pexels — https://www.pexels.com/photo/stylish-adidas-gray-running-shoe-on-white-background-28879459/ |
| Nike Runner | Pexels — https://www.pexels.com/photo/white-nike-running-shoes-1461048/ |
| Adidas Gazelle | Pexels — https://www.pexels.com/photo/adidas-gazelle-indoor-core-black-sneakers-19737598/ |
| Nike Dunk Low | Pexels — https://www.pexels.com/photo/black-and-white-nike-sneakers-11737178/ |
| Nike Dunk High | Pexels — https://www.pexels.com/photo/a-pair-black-and-green-nike-sneakers-5413301/ |
| Nike Air Max | Pexels — https://www.pexels.com/photo/nike-sneakers-lying-on-white-background-16947163/ |
| Air Jordan 1 | Pexels — https://www.pexels.com/photo/sports-shoes-against-white-background-5710077/ |
| Essential Tee | Pexels — https://www.pexels.com/photo/a-basic-white-t-shirt-18186106/ |
| Studio Tee | Pexels — https://www.pexels.com/photo/white-t-shirt-hanging-on-a-rack-11671964/ |
| Shadow Tee | Pexels — https://www.pexels.com/photo/a-black-shirt-hanging-on-the-wall-8532616/ |
| Fresh Tee | Pexels — https://www.pexels.com/photo/flat-lay-of-mint-green-t-shirt-with-cotton-stems-34156905/ |

Unsplash License: https://unsplash.com/license · Pexels License: https://www.pexels.com/license/
