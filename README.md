# EMBER FEST — Photo Gallery

A photo-heavy gallery page for **Ember Fest**, a fictional college cultural festival (Ashwood Institute of Arts & Technology, Edition VII). It was first built and measured in a deliberately **unoptimized** state, then optimized and measured again to show real performance gains.

## Technologies
HTML5 and CSS3 only. No frameworks, libraries or JavaScript.

## Structure
```
ember-fest/
├── stage-a/                baseline: index.html, style.css, images/*.jpg (full size)
├── stage-b/                optimized: index.html, style.css, images/*.webp
├── README.md
├── performance-report.md
└── screenshots/            before/after Lighthouse and Network captures
```

## Gallery features
- Header, intro, exactly twelve photos, footer
- CSS Grid: 1 column (<360px), 2 columns (mobile), 3 (tablet), 4 (desktop ≥1200px)
- Hover zoom and caption reveal; no horizontal overflow

## Image optimization
- Resized to 600×450 (~2× rendered width)
- Converted to WebP at quality ~75
- `loading="lazy"` on images below the fold; first three load immediately
- Explicit `width`/`height` on every image

## Run locally
Open `stage-b/index.html` (or `stage-a/index.html`) in a browser, or run `python3 -m http.server` inside a stage folder and visit `http://localhost:8000`. Performance numbers must be measured on the deployed site, not locally.

## Deployment
- Optimized: https://ember-fest-after.netlify.app/
- Baseline (unoptimized): https://ember-fest-before.netlify.app/

## Performance report
See [performance-report.md](performance-report.md).
