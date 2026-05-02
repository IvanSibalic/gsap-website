# FRAME//LESS — Portfolio Site Design Spec

**Date:** 2026-05-02  
**Project:** Freestyle photography studio single-page portfolio  
**Stack:** Pure HTML/CSS/JS, GSAP + ScrollTrigger + Draggable via CDN, Vercel deploy

---

## Overview

Single-page portfolio for the fake studio FRAME//LESS. Built to demonstrate GSAP animation skills to potential small business clients. No frameworks, no build step — one `index.html` deployed as a static site.

---

## File Structure

```
index.html          — entire site, one file
docs/               — project documentation
```

No asset pipeline. Images are hardcoded Unsplash URLs. Fonts via Google Fonts CDN.

---

## Sections (in order)

### `<nav>` — Fixed navigation
- Position: `fixed`, `z-index: 100`
- `mix-blend-mode: difference` so it reads over both light and dark images
- Left: "FRAME//LESS" logotype in Bebas Neue
- Right: 3 links — "WORK", "GALLERY", "CONTACT" (anchor links to sections)
- Nav link hover color: Acid Lime `#B5E550`

### `#hero` — Full-bleed hero, 100vh
- Background: full-bleed Unsplash street/urban photo (`?w=1600`)
- Overlay: `rgba(0,0,0,0.35)` to ensure headline legibility
- Headline: "FRAME//LESS" in Bebas Neue, large (clamp ~10vw–140px)
- The `//` characters rendered in Acid Lime `#B5E550`
- **Animation:** Characters split and staggered in on `DOMContentLoaded`
  - From: `y: 80, opacity: 0`
  - To: natural position, stagger `0.05s`, duration `0.8s`, ease `power3.out`
  - `//` fires last (slight extra delay) as a beat

### `#gallery` — Horizontal drag strip, 100vh
- Section is `100vh`, `overflow: hidden`
- Inner `.track`: flex row, 6–8 photos, each `40vw × 100vh` (desktop) / `70vw × 100vh` (mobile)
- Images: high-contrast urban Unsplash photos (`?w=800&h=1000&fit=crop`)
- **Animation:** `Draggable.create('.track', { type: 'x', bounds, inertia: true })`
- No arrows, no pagination, no indicators
- Cursor: `grab` default, `grabbing` on mousedown (CSS)
- Small label top-left: "DRAG" in monospace, 11px, Acid Lime

### `#work` — Pinned ScrollTrigger section
- Section height: `100vh` (pin provides the scrollable range)
- ScrollTrigger pins `#work` for `200vh` of scroll distance
- Contains 4 work series items, revealed sequentially as user scrolls through the pin
- Each item: series number (monospace, Acid Lime) + title (Bebas Neue, large) + small image
- Item entrance: `x: 60, opacity: 0` → natural, scrubbed via ScrollTrigger progress
- Series titles (invented): "NO. 01 — UNDERPASS", "NO. 02 — AFTER HOURS", "NO. 03 — STATIC", "NO. 04 — RAWLIGHT"

### `<footer>` — Minimal typographic footer
- Single row, `padding: 40px`
- Left: "FRAME//LESS" in Bebas Neue
- Right: "© 2026 — ALL RIGHTS RAW" in monospace, small
- Top border: 1px solid Acid Lime `#B5E550`
- Background: `#0a0a0a`

---

## Visual Language

### Color palette
| Role | Value |
|------|-------|
| Background | `#0a0a0a` |
| Primary text | `#f0f0f0` |
| Accent | `#B5E550` (Acid Lime) |

Accent used on: `//` in headline, nav link hover, work series numbers, gallery "DRAG" label, footer border.

### Typography
- **Display / UI:** Bebas Neue (Google Fonts CDN) — all caps, tracking normal to wide
- **Labels / metadata:** `font-family: monospace` system font — creates analog/technical contrast
- No body copy font needed

### Images
- Source: Unsplash, urban/street photography category
- Hero: 1 image, `?w=1600`
- Gallery: 6–8 images, `?w=800&h=1000&fit=crop`
- Work section: 4 images, `?w=600&h=400&fit=crop`
- All hardcoded URLs — no dynamic fetching

---

## Dependencies (CDN)

```html
<!-- Google Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&display=swap" rel="stylesheet">

<!-- GSAP -->
<script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/gsap.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/ScrollTrigger.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/Draggable.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/InertiaPlugin.min.js"></script>
```

---

## Animations Summary

| Animation | Trigger | Technique |
|-----------|---------|-----------|
| Hero text entrance | `DOMContentLoaded` | `gsap.from()` with stagger on split chars |
| Horizontal drag gallery | User drag | `Draggable.create()` with `inertia: true` |
| Work section reveal | Scroll (pinned) | `ScrollTrigger` with `scrub: true`, pin `200vh` |

---

## Deployment

- Vercel static deploy — push `index.html` to repo root, Vercel serves it automatically
- No build configuration needed
- `.gitignore` should include `.superpowers/`

---

## Out of Scope

- Contact form functionality
- Mobile-specific drag gallery adjustments beyond basic width change
- Morphing animations
- Button-based carousels
- Any animation beyond the three specified
