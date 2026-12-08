---
name: La fresque Ruinart
slug: fresque
source_url: https://fresque.ruinart.com/
kind: Interactive champagne fresco by Ruinart
language: en
derived_from: static source code of an archived clone (HTML, CSS, JS, asset manifest)
---

# La fresque Ruinart - design.md

> Luxury explorable illustration: Tailwind UI chrome over a huge drawn fresco, gold and olive palette, handwritten Caveat notes.

**Site:** https://fresque.ruinart.com/  
**Title:** La fresque Ruinart  
**What it is:** Interactive champagne fresco by Ruinart  
**Description meta:** Promenez-vous librement dans la fresque dessinée par l

## 1. Stack and architecture
- Code signals (string matches in the shipped files, so a library may be only mentioned, not used): GSAP, Lottie, Vite, Hydra/Active Theory engine
- Payload in archive: 14.4 MB across 50 JS files (1.3 MB), 1 CSS files (59 KB of CSS incl. inline)
- Asset mix: .js x50, .png x33, .woff2 x15, .woff x15, .jpg x14, .json x2, .html x2, .lottie x2

## 2. Colour

| Token | Value | Role |
|---|---|---|
| black | #282823 | rgb(40,40,35) default ink |
| true-black | #000000 | overlays |
| dark-grey | #585852 | secondary ink |
| dark-neige | #f0e8df | warm snow background |
| light-beige | #f8f3ee | page light |
| gold | #c4ab8e | Ruinart gold accent |
| green | #5e6426 | olive green |
| gradient-1 | #e6df96 | gradient start (rgb 230,223,150) |
| gradient-2 | #8c9446 | gradient end (rgb 140,148,70) |
| white | #ffffff | text on art |

Colours are defined as space-separated RGB triplets (`--colors-gold: 196,171,142`) so Tailwind can add alpha: `rgb(var(--colors-gold) / .5)`.

## 3. Typography

Version C Light (300) for UI and titles, Montserrat 400/500 for body and captions, Caveat 400 (handwritten, incl. Cyrillic subsets) for annotations. Hero numerals up to 10rem; line-height 90% to 1.21; tracking 0.

Measured from CSS:

| Property | Values |
|---|---|
| @font-face families | Caveat, Montserrat, Version C |
| Most-used font-size | 10rem, 2rem, .9375rem, .75rem, 1.5rem, 1.75rem |
| Line-height | 1, 1.21, 90%, 97% |
| Letter-spacing | 0em, inherit |
| Text-transform | uppercase (8), none (6) |

## 4. Layout, spacing, shape

Tailwind CSS, one main breakpoint at 1024px. The viewport is a pan/zoom surface over a large illustration ("Promenez-vous librement dans la fresque"). Circles (50%) for markers, pills (9999px) for controls, 1.5rem cards.

Measured from CSS:

| Property | Values |
|---|---|
| border-radius | 50%, 1.5rem, 9999px, inherit |
| @media widths | 1024px |
| max-width values | 94.66666666666667vw, 1.65625rem, 97.22222222222221vw, 6.145833333333333rem |
| box-shadow | var(--tw-ring-offset-shadow),var(--tw-ring-shadow),var(--tw-shadow, 0 0 #0000) ; none |
| mix-blend-mode | overlay, soft-light |

## 5. Motion

Easings: (.5,0,0,1) main, (.88,0,.12,1) for dramatic in/out, (0,0,0,1) for settling. Durations .8s, .5s, .15s. Free-pan inertia plus marker reveals.

Measured from CSS:

| Property | Values |
|---|---|
| cubic-bezier | cubic-bezier(.5,0,0,1), cubic-bezier(.88,0,.12,1), cubic-bezier(0,0,0,1) |
| durations | .8s, .5s, .15s, 1s, 0s, .6s |

## 6. Components and structure

Pan/zoom canvas, numbered hotspots, handwritten annotations, language toggle, chapter overlays.

## 7. Voice

French, poetic, invitation-based ("Promenez-vous librement").

## 8. How to recreate this design

1. Use RGB-triplet variables so alpha can be composed in Tailwind.
2. Gold #c4ab8e is the only accent; olive is for gradients behind art.
3. Use handwritten Caveat only for human annotations.
4. Let the artwork fill the viewport; UI is small pills and circles.

## 9. Provenance and limits

Everything above comes from reading the shipped source of the clone (CSS, HTML, JS strings, asset names and data files). Pixel output, WebGL shader results and runtime-only styles were not rendered, so visual claims about 3D scenes are inferred from asset names, config keys and library calls. Brand names, fonts and artwork belong to their owners; this file documents design decisions only and ships no assets.
