# Web Performance Case Study — VR Headsets Shop

A hands-on performance-optimization exercise on a small static e-commerce page.
The starting code comes from a web-performance course; my work here is the full
Lighthouse-driven optimization pass and the measurable before/after it produced.

**Live demo:** https://web-perfomance-b5efb.web.app

---

## What this project demonstrates

Rather than building a new app from scratch, the goal was to take an existing
page with real performance problems and show, step by step, how each Core Web
Vitals metric responds to a targeted fix. Every change is tied to a specific
Lighthouse audit finding.

## Results

Measured on Lighthouse 13.6 (Moto G Power emulation, Slow 4G throttling):

| Metric                           | Before   | After    |
|----------------------------------|----------|----------|
| Cumulative Layout Shift          | 0.605    | 0        |
| Total Blocking Time              | high     | 0–20 ms  |
| First Contentful Paint           | ~2.5 s   | 0.8 s    |
| Largest Contentful Paint         | ~5 s     | 2.9 s    |
| Critical-path latency            | 448 ms   | 289 ms   |
| Render-blocking requests         | 3        | 0 (1st-party) |

LCP remains in the "needs improvement" band on throttled mobile — the next
step (resizing `Hero_Desktop.webp` and adding a laptop breakpoint) is listed
in [Roadmap](#roadmap-next-steps-not-yet-applied) below.

### Lighthouse reports

**Desktop**

| Before | After |
|---|---|
| <img src="docs/Lighthouse_before_desktop.png" alt="Before — desktop" height="500"> | <img src="docs/Lighthouse_after_desktop.png" alt="After — desktop" height="500"> |

**Mobile (Moto G Power, Slow 4G)**

| Before | After |
|---|---|
| <img src="docs/Lighthouse_before_mobile.png" alt="Before — mobile" height="500"> | <img src="docs/Lighthouse_after_mobile.png" alt="After — mobile" height="500"> |

## Techniques applied

- **CLS → 0**
  - Removed inline `style="width:auto"` from the LCP hero image, so the
    `width`/`height` attributes can reserve the correct aspect-ratio box
  - Added explicit `width`/`height` to dynamically injected product images
  - Fixed an `onscroll` handler that was re-firing `loadProducts()` on every
    scroll tick, flooding the DOM with thousands of lazy-loaded images and
    inflating the CLS report

- **Rendering critical path**
  - Moved the cookie-consent third-party script out of `<head>` to the end of
    `<body>` to eliminate a render-blocking request
  - Added `defer` to first-party scripts so they no longer sit on the critical
    chain
  - Preloaded the three above-the-fold font files (`rel="preload" as="font"
    crossorigin`) to break the HTML → CSS → font chain

- **LCP**
  - Added `fetchpriority="high"` to the hero image
  - Verified the `<picture>` serves correctly sized sources per breakpoint
  - Experimented with `<link rel="preload" as="image">` for the hero — reverted
    after finding it starved CSS on Slow 4G and pushed FCP from 0.8 s → 2.1 s
    (a good reminder that preload is not a free optimization on narrow pipes)

- **Caching**
  - Replaced Firebase Hosting's default 1-hour `Cache-Control` with
    `max-age=31536000, immutable` for images, fonts, CSS and JS; HTML stays at
    `max-age=0, must-revalidate`. ~233 KiB saved on repeat visits.

- **Bug fixes found on the way**
  - Firebase deploy was publishing an empty site because `firebase.json` had
    `"public": "/"` (filesystem root) instead of `"."`
  - `cookieconsent.run()` was throwing `null.insertAdjacentElement` because the
    script ran before its target element existed

## Roadmap (next steps, not yet applied)

- Generate `Hero_Laptop.webp` (1440×670) and add a fourth `<source>` to the
  `<picture>` so viewports between 961–1440 px stop downloading the full
  1920 px version. Projected saving: ~67 KiB on affected devices.
- Re-encode hero images with quality 60–65 to further reduce bytes on Slow 4G.
- Convert font files from `.ttf` to `.woff2` (expected ~50 % smaller) and fix
  the invalid `font-style: light | medium | bold` declarations in
  `css/styles.css` (only `normal | italic | oblique` are valid values).
- Lazy-load the Google Tag Manager snippet on first user interaction instead
  of loading it in `<head>`.

## Running locally

Nothing to build — open `index.html` directly, or:

```bash
npx serve .
```

## Deploy

```bash
firebase deploy
```

Caching headers are defined in `firebase.json`. When updating a cached asset,
version its filename (e.g. `styles.v2.css`) or append a query string to force
revalidation.
