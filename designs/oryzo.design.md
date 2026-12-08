---
name: Oryzo AI
slug: oryzo
source_url: https://oryzo.ai/
kind: Product microsite - the "unnecessarily sophisticated cork coaster" (designed by Lusion)
language: en
derived_from: static source code of an archived clone (HTML, CSS, JS, asset manifest)
---

# Oryzo AI - design.md

> Satirical AI-product launch: black, cork-orange glow, cream text, Literata serif, DM Mono caps labels, playful interactions.

**Site:** https://oryzo.ai/  
**Title:** ORYZO AI  
**What it is:** Product microsite - the "unnecessarily sophisticated cork coaster" (designed by Lusion)  
**Description meta:** A physical product, reimagined for the AI era, proving even the smallest idea can feel extraordinary.

## 1. Stack and architecture
- Code signals (string matches in the shipped files, so a library may be only mentioned, not used): three.js, Rive, Astro, WebGPU, Postprocessing, Gaussian splat (.sog/.splat)
- Payload in archive: 16.5 MB across 2 JS files (1.1 MB), 1 CSS files (68 KB of CSS incl. inline)
- Asset mix: .webp x64, .buf x17, .png x14, .pdf x4, .json x2, .html x2, .sog x2, .woff2 x2

## 2. Colour

| Token | Value | Role |
|---|---|---|
| black | #000000 | page |
| cream | #ffedd7 | text and 40/50/20% alpha ramps |
| cork-orange | #e07010 | primary accent |
| glow-orange | #ff8c00 | glow / pulse (shadow 0 0 10px 3px #ff8c0099, 0 0 60px 45px #e6500a40) |
| ember | #dc5000 | gradient end (rgb 220,80,0) |
| espresso | #100904 | deep brown surface |
| coral | #ff6b6b | accent / error |
| cork-brown | #6c5f51 | muted text |

Dark with a warm, lit-from-within feel; inset glow `inset 0 0 .75em var(--glow-color)` on buttons.

## 3. Typography

Variable families: `--display-font: halyard-display-variable`, `--text-font: halyard-text-variable`, plus Literata (200-900) and DM Mono 400. Mono is uppercase for buttons and tags. Sizes come from tokens (`--h3`, `--sub1`, `--sub2`, `--body2`, `--body3`, `--btn`) and a pixel unit `--px`.

Measured from CSS:

| Property | Values |
|---|---|
| @font-face families | DM Mono, Literata |
| Most-used font-size | var(--h3), var(--default), var(--btn), calc(var(--px) * 220), var(--sub1), var(--sub2) |
| Line-height | 1, 1.2, 1.5, 1.09 |
| Letter-spacing | -.018em, .018em |
| Text-transform | uppercase (20), none (3), unset (1) |

## 4. Layout, spacing, shape

16-column custom grid: `--grid-columns: 16`, `--site-padding-x: 3.125vw`, `--site-row-height`, `--grid-span-1..16`. Single mobile breakpoint 767.98px. Radius token `--r`; pills 3em; circles 50%.

Measured from CSS:

| Property | Values |
|---|---|
| border-radius | var(--r), 50%, 3em, 2em, 100% |
| @media widths | 767.98px, 768px |
| max-width values | 767.98px |
| box-shadow | inset 0 0 .75em var(--glow-color) ; 0 0 10px 3px #ff8c0099,0 0 60px 45px #e6500a40 |

## 5. Motion

Keyframes: `bikini-btn-pulse-animation`, `grip-instruction-wheel-dash`, `hero-card-dot-blink`, `newsletter-btn-loading`. One overshoot easing cubic-bezier(.3,0,.66,-.3) for pops; .18/.2/.3/1s durations.

Measured from CSS:

| Property | Values |
|---|---|
| cubic-bezier | cubic-bezier(.3,0,.66,-.3) |
| durations | .18s, .3s, .2s, 1s, .5s, .25s |
| @keyframes | bikini-btn-pulse-animation, grip-instruction-wheel-dash, hero-card-dot-blink, newsletter-btn-loading |

## 6. Components and structure

Hero with PLAY and "Try to hover hand", 3D coaster with flip/grip interactions ("Smart flip encryption", "Grip-locked Antislip technology"), "Oryzo-1" model, newsletter with loading state, downloadable .OBJ model, Paper link.

Heading outline found in the HTML:

- h4: Designed by Lusion, the award-winning design studio.
- h2: isn’t just a coaster.
- h1: Powered by AI *
- h4: Oryzo-1
- h4: So portable, it's wearable
- h3: Elevate your coffee experience
- h3: Thermodynamic stability
- h3: Now 37.9% More Circular
- h2: Smart flip encryption
- h2: Grip-locked Antislip technology

Navigation / link labels: Paper | MODEL (.OBJ) | Code coming soon | lusion.co | Lusion | business@lusion.co | hello@lusion.co | X | Instagram | Linkedin | Terms & Conditions | Privacy Policy

## 7. Voice

Deadpan parody of AI marketing: "isn't just a coaster." "Powered by AI *" "Now 37.9% More Circular".

## 8. How to recreate this design

1. Black + cream + one orange; the glow is the brand.
2. Use a 16-col grid with CSS-variable spans.
3. Mono uppercase for every control.
4. Keep jokes in the copy, never in the layout.

## 9. Provenance and limits

Everything above comes from reading the shipped source of the clone (CSS, HTML, JS strings, asset names and data files). Pixel output, WebGL shader results and runtime-only styles were not rendered, so visual claims about 3D scenes are inferred from asset names, config keys and library calls. Brand names, fonts and artwork belong to their owners; this file documents design decisions only and ships no assets.
