# STRATA — Sportswear Storefront

A responsive, editorial-style sportswear storefront built with semantic HTML, CSS, and vanilla JavaScript.

## Current experience
- Campaign film section with scroll-controlled playback.
- Responsive navigation and mobile layout.
- Product collection with category filters.
- Shopping bag with quantity controls and subtotal calculation.
- Product imagery and campaign/editorial sections.
- Newsletter interaction placeholder.

## Run locally

This is a plain static site with no build step. From the repository root, run:

```bash
python -m http.server 4173
```

Then open http://localhost:4173.

## Campaign video

The committed campaign video is:

```
media/campaign-film-github-optimized.mp4
```

The page references it as `media/campaign-film-github-optimized.mp4`. Keep the filename and directory in sync with the `src` attribute on the `campaignVideo` element in `index.html`.

Video details: H.264 MP4, 1280×720, 24 fps, 11.625 seconds, approximately 2.32 MB, encoded with keyframes every 0.5 seconds for more responsive seeking. The video is muted and inline, and its playback position is controlled by the campaign section's scroll progress.

## Prototype limitations

This is a frontend prototype, not a live commerce backend:
- Product catalogue and prices are illustrative sample data in `index.html`.
- Bag state is in memory and is lost on refresh.
- Checkout does not create orders or collect payment.
- Account and newsletter flows are not connected to services.
- Inventory, shipping, tax, fraud controls, order emails, admin tools, and analytics are not implemented.

Do not accept real customer payments until the backend, payment verification/webhooks, order lifecycle, and security controls are implemented and tested.

## Deployment

The repository contains a root-level static site. No Vercel project connected to this repository was found during the latest deployment check. Configure a static host before treating the site as live, then verify the film on desktop and a real mobile device.

## Brand

The temporary storefront identity is **STRATA®**. Rename it once the final brand name and identity are confirmed.
