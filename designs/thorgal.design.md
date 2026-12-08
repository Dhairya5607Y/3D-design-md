---
name: Thorgal
slug: thorgal
source_url: https://www.thorgal.com/
kind: Official universe of the Thorgal comic saga
language: fr
derived_from: static source code of an archived clone (HTML, CSS, JS, asset manifest)
---

# Thorgal - design.md

> Norse-fantasy portal: Astro site with 3D GLB "doors", dark stone and parchment gold, hand-drawn Artifex display face, sound toggle.

**Site:** https://www.thorgal.com/  
**Title:** Thorgal | Univers officiel de la saga culte  
**What it is:** Official universe of the Thorgal comic saga  
**Description meta:** Plongez dans l’univers de Thorgal, la saga mythique entre mythologie nordique, aventure et heroic fantasy. Découvrez les albums, personnages et auteurs d’une série culte.

## 1. Stack and architecture
- Code signals (string matches in the shipped files, so a library may be only mentioned, not used): Lenis smooth scroll, Astro, Draco geometry, KTX2/Basis textures, Barba/Swup transitions
- Payload in archive: 35.4 MB across 36 JS files (387 KB), 1 CSS files (232 KB of CSS incl. inline)
- Asset mix: .js x36, .glb x10, .jpg x4, .woff2 x4, .woff x3, .otf x3, .json x2, .html x2

## 2. Colour

| Token | Value | Role |
|---|---|---|
| stone | #1b1b1b | theme-color / dark page |
| ink | #1a1a1a | text on light |
| night | #22201d | warm dark surface |
| smoke | #d6d4d1 | light text / panels |
| parchment | #b8a88a | gold-parchment accent |
| grey | #838383 | muted |
| black | #000000 | overlay base |
| white | #ffffff | text on dark |

Dark stone with warm parchment accents, plus black alpha steps (5/10/50%).

## 3. Typography

Artifex Hand CF (400/700/900) for titles, Mulish (400/700) for body. Tailwind v4 scale (`--text-5xl`, `--text-2xl`), tracking -2px on display. French copy.

Measured from CSS:

| Property | Values |
|---|---|
| @font-face families | Artifex Hand CF-046c0ff99cd55ef3, Mulish-9c8e18cc8744f1a9 |
| Most-used font-size | .875em, var(--text-5xl), var(--text-2xl), inherit, 1.25em, var(--text-base) |
| Line-height | 1, 1.5, var(--tw-leading,var(--text-5xl--line-height)), var(--tw-leading,var(--text-2xl--line-height)) |
| Letter-spacing | inherit, calc(var(--tracking-widest) * -1), -2px, .06rem |
| Text-transform | none (2), uppercase (2) |

## 4. Layout, spacing, shape

Astro (`_astro/`) with Tailwind v4 breakpoints 40/48/64/80rem. Five numbered "portes" (doors): 01 L'univers, 02 Les albums, 03 Les personnages, 04 Les auteurs, 05 La communauté, plus Actualités. 10 GLB models drive the doors. PhotoSwipe (`pswp-*` keyframes) for galleries.

Measured from CSS:

| Property | Values |
|---|---|
| border-radius | 0, var(--radius-xl), calc(var(--radius) + .25rem), .3125rem, .375rem |
| @media widths | 48rem, 64rem, 80rem, 40rem, 96rem |
| max-width values | 65ch, 40rem, 48rem, 64rem |
| box-shadow | var(--tw-inset-shadow),var(--tw-inset-ring-shadow),var(--tw-ring-offset-shadow),var(--tw-r ; none |
| mix-blend-mode | difference |

## 5. Motion

Keyframes `enter`, `exit`, `pulse`, `pulse-active`, `scroll-fade-in-left`; .3s/.9s/.15s durations, Tailwind ease curves; loader with counter ("0 Découvrir"), toggleable ambient sound ("Activer ou désactiver le son").

Measured from CSS:

| Property | Values |
|---|---|
| cubic-bezier | cubic-bezier(.4,0,.2,1), cubic-bezier(0,0,.2,1), cubic-bezier(.4,0,.6,1), cubic-bezier(.4,0,.22,1) |
| durations | .3s, .9s, .15s, .2s, .1s, .5s |
| @keyframes | enter, exit, pswp-clockwise, pulse, pulse-active, scroll-fade-in-left, scroll-fade-left-anim, scroll-fade-out-right, spin |

Accessibility signals: respects prefers-reduced-motion, uses CSS scroll/view timelines.

## 6. Components and structure

Numbered door navigation, loader with progress, album and character galleries, sound toggle, skip-to-content link, Matomo analytics (scripts/matomo.js).

Heading outline found in the HTML:

- h2: L'univers
- h2: Les albums
- h2: Les personnages
- h2: Les auteurs
- h2: La communauté

Navigation / link labels: Aller au contenu principal | 01 L'univers | 02 Les albums | 03 Les personnages | 04 Les auteurs | 05 La communauté | Actualités | Découvrir l'univers | Découvrir les albums | Découvrir les personnages | Découvrir les auteurs | Découvrir la communauté

## 7. Voice

Epic, French: "Plongez dans l'univers de Thorgal, la saga mythique entre mythologie nordique, aventure et heroic fantasy."

## 8. How to recreate this design

1. Number the primary sections 01-05 and treat each as a door.
2. Hand-drawn display face + clean humanist body.
3. Always provide a sound toggle and a skip link.
4. Use GLB models, one per section, instead of illustrations.

## 9. Provenance and limits

Everything above comes from reading the shipped source of the clone (CSS, HTML, JS strings, asset names and data files). Pixel output, WebGL shader results and runtime-only styles were not rendered, so visual claims about 3D scenes are inferred from asset names, config keys and library calls. Brand names, fonts and artwork belong to their owners; this file documents design decisions only and ships no assets.
