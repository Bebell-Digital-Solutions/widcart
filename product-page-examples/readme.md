
<img src="https://ik.imagekit.io/nfctechnology/widcart/banners/Macbook-Air-bebell-digital-solutions.github.io%20(1).webp" alt="Atelier Noir — Product Page Presets" width="100%" />


# Atelier Noir — Product Page Presets (Demo Section)

This folder contains a standalone **product page demo section** for the Atelier Noir catalog. It provides a landing page that links to three individual product detail pages, each demonstrating a different type of product option:

1. **Color variants** — circular color swatches
2. **Clothing size variants** — size pills (XS–XXL)
3. **Shoe size variants** — EU shoe size pills (38–45)

Each product page is fully self-contained (no top navbar, no footer) so it can be dropped into any storefront, previewed in isolation, or used as a starting point for a real product template.

---

## Files in This Section

| File | Purpose |
|------|---------|
| `demo-products.html` | Landing page with the top banner and three cards linking to each demo page. |
| `product-color.html` | Product page preset — **color swatches only**. |
| `product-clothing.html` | Product page preset — **color swatches + clothing sizes**. |
| `product-shoe.html` | Product page preset — **color swatches + shoe sizes**. |
| `README.md` | This document. |

> **Important:** Keep all four HTML files in the **same folder** so the relative links on the landing page resolve correctly.

---

## Quick Start

1. Place all files in the same directory.
2. Open `demo-products.html` in a browser.
3. Click any of the three cards to open its product page.

No build step, no dependencies to install — everything loads from CDNs (Tailwind CSS, Google Fonts) and uses inline vanilla JavaScript.

---

## The Landing Page (`demo-products.html`)

The landing page mirrors the main catalog's hero banner and presents three product cards in a responsive grid:

- **Top banner** — same image, gradient overlay, collection badge, headline, and CTA as the main storefront. Its button scrolls to the demo cards.
- **Three cards** — each styled like a catalog product card with:
  - Product image and label badge
  - Category, product name, short description
  - A small **"Demo:"** preview row showing the color dots and the option type being demonstrated
  - Price and a "View Demo →" link
- Each card is a plain `<a href="…">` linking to the corresponding standalone product page.

---

## Product Page Presets

All three product pages share the same layout and behavior — they differ only in which option controls they render.

### Shared layout

- **Left column:** Image gallery
  - Large square main image
  - Up to 4 clickable thumbnails beneath it (5-column strip)
  - Clicking a thumbnail swaps the main image with a soft fade
  - Label badge (e.g. `NEW`, `BESTSELLER`) pinned to the top-right of the main image
- **Right column:** Product information
  - Category, product name, price
  - Full description
  - Option sections (conditional — see presets below)
  - Quantity stepper + **Add to Cart** button
  - Specifications & Craft list
- **Toast notification** — confirms the selected options and quantity when adding to cart
- **No navbar, no footer** — the page is just the product detail section, centered with generous padding

### Preset 1 — Color Variants (`product-color.html`)

**Product:** Solis Matte Table Lamp — $185.00

Demonstrates **circular color swatches**:

- Row of round swatches with a white ring, drop shadow, and inner border so even light colors are clearly visible
- Selected swatch gets a bold black ring
- The selected color name appears next to the "Colour" label
- Colors: Matte Black, Brushed Silver, Warm Sand

**Use this preset when** a product varies only by color/finish and has no size options.

### Preset 2 — Clothing Sizes (`product-clothing.html`)

**Product:** Atelier Heavyweight Tee — $68.00

Demonstrates **color swatches + clothing size pills**:

- Color row (Bone, Ink, Olive, Brick) as circular swatches
- Clothing size row: `XS · S · M · L · XL · XXL` as boxy pills
- Selected size pill inverts to black background with white text
- A "Size Guide" link sits beside the "Size" label

**Use this preset when** a product has both color/finish variants and standard apparel sizing.

### Preset 3 — Shoe Sizes (`product-shoe.html`)

**Product:** Kanso Runner — Leather — $215.00

Demonstrates **color swatches + shoe size pills**:

- Color row (White / Gum, All Black, Sand / Gum) as circular swatches
- Shoe size row labeled **"Shoe Size (EU)"**: `38 · 39 · 40 · 41 · 42 · 43 · 44 · 45`
- Same pill styling and selection behavior as clothing sizes
- A "Size Guide" link sits beside the label

**Use this preset when** a product has color/finish variants and numeric footwear sizing.

---

## How the Option Controls Work

### Data model

Each product page defines a single `PRODUCT` object at the top of its `<script>` block:

```js
const PRODUCT = {
  id: 1,
  name: "Solis Matte Table Lamp",
  category: "Lighting",
  label: "NEW",
  labelStyle: "bg-black text-white",
  price: 185.00,
  fullDesc: "...",
  images: [ /* 1–5 image URLs */ ],
  colors: [
    { name: "Matte Black", hex: "#1a1a1a" },
    { name: "Brushed Silver", hex: "#b8bcc2" },
    { name: "Warm Sand", hex: "#d8c3a5" }
  ],
  // clothingSizes: ["XS","S","M","L","XL","XXL"],   // clothing preset
  // shoeSizes: ["38","39","40","41","42","43","44","45"], // shoe preset
  specs: [ "...", "...", "...", "..." ]
};
