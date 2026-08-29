# Shahad Haider — Portfolio

Single-page portfolio. Canonical URL: **https://shahdtech.com/**

## Structure

```
index.html              Entire site: markup, styles, and scroll/animation logic
image-slot.js           Drop-in image placeholder web component (project screenshots)
support.js              Component runtime (generated — do not edit by hand)
assets/                 Production images referenced by the page
uploads/                Source material and reference scans (not shipped)
.image-slots.state.json Persisted framing/crop for image slots
```

The page is one self-contained document by design. Styling is inline so the
page paints top-to-bottom as it loads; only rules that cannot be expressed
inline (`@keyframes`, resets, breakpoints, document metadata) live in the
single `<helmet>` style block at the top.

## Sections

| Anchor | Section |
| --- | --- |
| `#top` | Hero |
| `#about` | 01 — Engineering with purpose |
| `#values` | 02 — What I stand for |
| `#think` | 03 — How I think |
| `#stack` | Tech stack |
| `#work` | Selected work (UMS, LMS, FOMS, Data Automation) |
| `#case` | Case study |
| `#timeline` | Timeline |
| `#contact` | Contact |

## Image slots

Four author-supplied screenshots render from `assets/`. Each slot has a unique
id so dropping a new image affects only that project:

| Slot id | Project | Asset |
| --- | --- | --- |
| `shot-ums` | University Management System | `assets/project-ums.webp` |
| `shot-lms` | Educational LMS | `assets/project-lms.webp` |
| `shot-foms` | FOMS — Martyrs Foundation | `assets/project-foms.webp` |
| `shot-automation` | Data Automation System | `assets/project-automation.webp` |

## External links

Defined once each, in the hero and contact sections:

- CV — Google Drive
- LinkedIn — `/in/shahd-haider-majeed-b43338243`
- YouTube — `@shahadh.majeed1361`
- Email — `shahad363hr@gmail.com`

## Motion

Scroll-driven effects (starfield, node fields, section reveals, the 02/03
progress rails) are throttled with `requestAnimationFrame`, attached with
`{ passive: true }`, and removed on unmount. Every effect checks
`prefers-reduced-motion`; when set, animated states resolve to their final
appearance instead of running.
