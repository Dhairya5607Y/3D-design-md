---
name: Of/Horse
slug: ofhorse
source_url: https://exhibition.ofhorse.se/
kind: Scroll-driven 3D exhibition on equine arena surfaces
language: en
derived_from: static source code of an archived clone (HTML, CSS, JS, asset manifest)
---

# Of/Horse - design.md

> Museum-like exhibition: warm paper background, ink-black type, serif italics, 8-11px mono micro-labels, numbered stations.

**Site:** https://exhibition.ofhorse.se/  
**Title:** Of/Horse — How Arena Footing Interacts With the Horse  
**What it is:** Scroll-driven 3D exhibition on equine arena surfaces  
**Description meta:** A scroll-driven 3D exhibition on equine arena surfaces: how impact firmness, cushioning, responsiveness, grip and uniformity shape every stride.

## 1. Stack and architecture
- Code signals (string matches in the shipped files, so a library may be only mentioned, not used): three.js, Lenis smooth scroll, React, Next.js, WebGPU, Hydra/Active Theory engine, Howler/WebAudio
- Payload in archive: 6.4 MB across 16 JS files (1.3 MB), 1 CSS files (57 KB of CSS incl. inline)
- Asset mix: .js x16, .woff2 x15, .png x7, .svg x4, .jpg x3, .json x2, .ico x2, .html x2

## 2. Colour

| Token | Value | Role |
|---|---|---|
| paper | #efeee9 | theme-color / page |
| ink | #171713 | dark text |
| black | #000000 | text |
| white | #ffffff | light text on dark |
| black-30 | #0000004d | 30% hairlines |
| white-35 | #ffffff59 | 35% overlays |
| white-70 | #ffffffb3 | 70% text on dark |

Light paper with alpha-based text ramps (black at 30/45/55%, white at 25/35/45/70%) rather than separate greys.

## 3. Typography

Geist (100-900 variable) for UI, Geist Mono for labels and counters (9px/8px/10px/11px), Playfair Display for the editorial serif accent ("Every stride is an interaction."). Tracking .2em on micro labels.

Measured from CSS:

| Property | Values |
|---|---|
| @font-face families | Geist, Geist Fallback, Geist Mono, Geist Mono Fallback, Playfair Display, Playfair Display Fallback |
| Most-used font-size | 9px, var(--text-xs), 8px, var(--text-sm), 10px, 11px |
| Line-height | var(--tw-leading,var(--text-xs--line-height)), 1, var(--tw-leading,var(--text-sm--line-height)), .96 |
| Letter-spacing | inherit, .2em, -.03em, -.04em |
| Text-transform | uppercase (1) |

## 4. Layout, spacing, shape

Next.js + Tailwind v4 tokens (`--text-xs`, `--radius-sm`), breakpoints 40rem / 48rem / 64rem. Fixed HUD: progress counter ("00 / Interaction"), previous/next, preloader ("Opening the exhibition... 00 %"). Stations: Impact Firmness, Cushioning, Responsiveness, Grip, Uniformity.

Measured from CSS:

| Property | Values |
|---|---|
| border-radius | 0, 3.40282e38px, var(--radius-sm) |
| @media widths | 40rem, 380px, 48rem, 64rem |
| max-width values | 34ch, 38ch, 18rem, 24rem |
| box-shadow | var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--t ; none |
| mix-blend-mode | difference |

## 5. Motion

Scroll-driven: scroll position maps to a 3D camera/model timeline. Tailwind transitions (.15s/.3s/.5s, ease (.4,0,.2,1)). A React hydration warning (#412) exists in the clone and is not a design feature.

Measured from CSS:

| Property | Values |
|---|---|
| cubic-bezier | cubic-bezier(.4,0,.2,1) |
| durations | .15s, .3s, .5s |

Accessibility signals: has prefers-color-scheme rules.

## 6. Components and structure

Preloader with percentage, station index, previous/next chips, labelled hoof/surface 3D model, "Scroll to explore" prompt.

Heading outline found in the HTML:

- h1: Every stride is an interaction.
- h2: A surface is always changing.
- h2: How the surface interacts with the horse
- h2: Impact Firmness
- h2: Cushioning
- h2: Responsiveness
- h2: Grip
- h2: Uniformity

## 7. Voice

Calm, scientific, exhibition label tone ("Between the hoof and the surface").

## 8. How to recreate this design

1. Warm paper + ink; use alpha ramps for greys.
2. Serif only for the big phrase, mono for every counter/label.
3. Number every station (00 / 05) and show a persistent HUD.
4. Tie 3D camera progress directly to scroll.

## 9. Provenance and limits

Everything above comes from reading the shipped source of the clone (CSS, HTML, JS strings, asset names and data files). Pixel output, WebGL shader results and runtime-only styles were not rendered, so visual claims about 3D scenes are inferred from asset names, config keys and library calls. Brand names, fonts and artwork belong to their owners; this file documents design decisions only and ships no assets.
