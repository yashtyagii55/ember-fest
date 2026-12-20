# Ember Fest — Performance Report

## A. Introduction

Ember Fest is the invented annual cultural festival of the fictional Ashwood Institute of Arts & Technology (Edition VII, 2026). This project is a twelve-photo gallery page built in two stages to show real frontend performance engineering:

1. **Stage A (baseline):** full-size original JPGs, plain `<img>` tags, no lazy loading, no dimensions.
2. **Stage B (optimized):** resized, WebP-converted images with explicit dimensions and lazy loading.

Both versions were deployed and measured on the live URL. Nothing in this report is estimated.

## B. Before / after comparison

**Tool and conditions (identical for both sites):** PageSpeed Insights (Lighthouse 13.8.0, run on Google's servers), Mobile tab: emulated Moto G Power, Slow 4G throttling, single page load. Both sites were deployed on Netlify. Because the tests were run from a phone, Chrome DevTools was not used, so the Network panel's "transferred" figure was not available; page weight is taken from PageSpeed Insights' "total size" audit instead (still pending, see below).

- Before (unoptimized): https://ember-fest-before.netlify.app/ — measured 17:04 IST, 20 Dec 2026
- After (optimized): https://ember-fest-after.netlify.app/ — measured 17:32 IST, 20 Dec 2026

**Representative result = median of three Mobile runs per site:**

| Metric (Mobile) | Before | After |
|---|---|---|
| Performance Score | 99 | 100 |
| Largest Contentful Paint | 1.1 s | 1.1 s |
| Total Page Weight (PSI "total size") | 4,505 KiB (~4.4 MiB) | 433 KiB |

Page weight is ~90% lower (4,505 → 433 KiB, about 10× smaller).

Supporting Mobile metrics (median of three runs):

| Metric (Mobile) | Before | After |
|---|---|---|
| First Contentful Paint | 1.1 s | 1.1 s |
| Total Blocking Time | 0 ms | 0 ms |
| Cumulative Layout Shift | 0.003 | 0.001 |
| Speed Index | 2.6 s | 2.4 s |

Desktop tab (single run each, for reference only):

| Metric (Desktop) | Before | After |
|---|---|---|
| Performance Score | 100 | 100 |
| LCP | 0.4 s | 0.3 s |
| CLS | 0 | 0.001 |
| Speed Index | 0.5 s | 0.5 s |

**Individual Mobile runs** (PageSpeed Insights, same settings):

| Run | Site | Time (IST) | Score | LCP | Speed Index | CLS |
|---|---|---|---|---|---|---|
| 1 | Before | 17:04 | 100 | 1.1 s | 1.2 s | 0.003 |
| 2 | Before | 17:36 | 99 | 1.6 s | 2.6 s | 0.003 |
| 3 | Before | 17:37 | 95 | 1.1 s | 5.6 s | 0 |
| 1 | After | 17:32 | 100 | 1.1 s | 2.4 s | 0.001 |
| 2 | After | 17:39 | 100 | 1.1 s | 2.3 s | 0 |
| 3 | After | 17:41 | 100 | 1.1 s | 2.5 s | 0.001 |

Medians: Before = score 99, LCP 1.1 s, Speed Index 2.6 s. After = score 100, LCP 1.1 s, Speed Index 2.4 s.

**Run-to-run variance.** The unoptimized site ranged from score 95 to 100 and Speed Index 1.2 s to 5.6 s across three runs. The optimized site was steadier: score 100 and Speed Index 2.3–2.5 s every time. Three runs is a small sample, so this is an observation, not proof.

## B2. Image file sizes (measured on disk, not Lighthouse)

These are real file sizes of the 12 images used in each version. They are **not** the Lighthouse or Network-panel figures, which still need to be recorded from the deployed sites. The baseline JPGs are ~2350 px wide Unsplash downloads (the sender's app may have shrunk them, so true originals could be larger); the optimized WebPs are 600×450.

| Image | Baseline JPG | Optimized WebP |
|---|---|---|
| festival-01 | 221 KB | 22 KB |
| festival-02 | 217 KB | 13 KB |
| festival-03 | 729 KB | 78 KB |
| festival-04 | 161 KB | 18 KB |
| festival-05 | 213 KB | 32 KB |
| festival-06 | 213 KB | 21 KB |
| festival-07 | 881 KB | 42 KB |
| festival-08 | 270 KB | 27 KB |
| festival-09 | 551 KB | 54 KB |
| festival-10 | 310 KB | 36 KB |
| festival-11 | 317 KB | 38 KB |
| festival-12 | 404 KB | 33 KB |
| **Total** | **4486 KB (~4.4 MB)** | **413 KB** |

Image bytes fall by 90.8% (before any lazy loading, which only affects what loads initially).

## C. Optimization changes

1. **Image resizing.** Originals (~2350 px wide) were resized to 600×450 (4:3), about twice the largest rendered width (~290 px in the 4-column desktop layout). The browser no longer downloads pixels it never displays.
2. **WebP conversion.** Images re-encoded as WebP at quality 75 (via Squoosh or `optimize.py`), cutting bytes per image with acceptable visual quality.
3. **Lazy loading.** Images 4–12 (below the fold) use `loading="lazy"` and `decoding="async"`, so they are fetched only as the visitor scrolls. Images 1–3 load immediately; image 1 also has `fetchpriority="high"` because it is the likely LCP element.
4. **Width and height attributes.** All twelve images declare `width="600" height="450"`, matching their intrinsic 4:3 ratio, so the browser reserves space and avoids layout shift.

## D. Results

**What improved: page weight, by a large margin.** Total size fell from 4,505 KiB to 433 KiB (about 90% less) as measured by PageSpeed Insights on the deployed sites. This matches the on-disk image totals (4,486 KB → 413 KB, section B2). A visitor on a slow or metered connection downloads roughly a tenth of the data.

**Which optimization contributed most:** resizing and WebP conversion together. The originals were ~2350 px wide but are displayed at under 300 px, so most bytes were never visible. I did not measure resizing and WebP separately, so I cannot say how the saving splits between them. Lazy loading defers photos 4–12 until scrolled to, which helps further on a first visit, but PageSpeed's total-size figure may still include images it loads while scrolling, so I did not isolate its effect either.

**Did LCP improve? No measurable change.** LCP was 1.1 s for the median run on both sites. The LCP element is the headline text, not a photograph, so image size does not affect it here, and the site is served from a fast CDN.

**Performance score:** median 99 before, 100 after. The before score ranged 95–100, so this difference is within normal variation and is not claimed as an improvement.

**Speed Index:** median 2.6 s before, 2.4 s after. Not a meaningful difference given the before range of 1.2–5.6 s.

**Layout shift:** CLS was already close to zero for both (median 0.003 before, 0.001 after). The explicit width and height attributes made no measurable difference on this page.

**Remaining limitations and honesty notes:**
- Measured with PageSpeed Insights on a phone, not Chrome DevTools, so page weight is PSI's "total size" and not the Network panel's "transferred" figure. DevTools Network screenshots are _PENDING_ (optional).
- Three runs per site, taken within about 40 minutes.
- The baseline images were ~2350 px wide (possibly downscaled by the app that sent them). Camera originals of 4000+ px would likely make the page-weight gap larger.
- Lighthouse scored the unoptimized page near 100 already, so this project demonstrates a large reduction in data transferred rather than a large change in Lighthouse score.

## E. Screenshots

- Before, PageSpeed Mobile: `screenshots/before-pagespeed-mobile.jpg`
- Before, PageSpeed Desktop: `screenshots/before-pagespeed-desktop.jpg`
- Before, PageSpeed Mobile runs 2 and 3: `screenshots/before-pagespeed-mobile-run2.jpg`, `screenshots/before-pagespeed-mobile-run3.jpg`
- After, PageSpeed Mobile runs 2 and 3: `screenshots/after-pagespeed-mobile-run2.jpg`, `screenshots/after-pagespeed-mobile-run3.jpg`
- After, PageSpeed Mobile: `screenshots/after-pagespeed-mobile.jpg`
- After, PageSpeed Desktop: `screenshots/after-pagespeed-desktop.jpg`
- Network-panel (DevTools) screenshots for before and after: _PENDING_
