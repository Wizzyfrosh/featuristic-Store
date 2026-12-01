# STRATA — Sportswear Storefront

A responsive, editorial-style sportswear storefront built with semantic HTML, CSS, and vanilla JavaScript.

## Current experience
- Campaign film section designed for scroll-controlled playback.
- Responsive navigation and mobile layout.
- Product collection with category filters.
- Shopping bag with quantity controls and subtotal calculation.
- Product imagery and campaign/editorial sections.
- Newsletter interaction placeholder.

## Run locally
This is a static site. From the repository root, run:

```bash
python -m http.server 4173
```

Then open http://localhost:4173.

You can also use any static hosting provider (including GitHub Pages or Vercel).

## Campaign video asset

The campaign video is intentionally **not included in this first source commit**. The page expects it at:

```
/media/campaign-film.mp4
```

Place the optimized MP4 at `public/media/campaign-film.mp4` if using Vite, or `media/campaign-film.mp4` at the root for this plain static version. The video should be H.264 MP4, muted, and web-optimized with the `faststart` flag.

The source clip was inspected as 1280×720, 30 fps, approximately 11.6 seconds. A web-optimized copy was produced locally, but the repository upload integration used for this initial commit cannot transfer binary media files. Until the asset is uploaded, the campaign section displays a fallback message instead of a broken player.

## Important production gaps
This is a frontend prototype, not a live commerce backend:
- Product catalogue and prices are sample data in `index.html`.
- Bag state is in memory and is lost on refresh.
- Checkout does not create orders or collect payment.
- Account and newsletter flows are not connected to services.
- Inventory, shipping, tax, fraud controls, order emails, admin tools, and analytics are not implemented.

Do not accept real customer payments until the backend, payment verification/webhooks, order lifecycle, and security controls are implemented and tested.

## Brand
The temporary storefront identity is **STRATA®**. Rename it once the final brand name and identity are confirmed.
