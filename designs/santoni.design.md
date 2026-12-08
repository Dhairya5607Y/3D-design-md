---
name: Santioni Spirits
slug: santoni
source_url: https://santionispirits.com/
kind: Ready-to-pour cocktails brand
language: en
derived_from: static source code of an archived clone (HTML, CSS, JS, asset manifest)
---

# Santioni Spirits - design.md

> Playful-luxe WebGL brand site on the Hydra/UIL toolchain: signal red, glass and liquid shaders, rounded display type.

**Site:** https://santionispirits.com/  
**Title:** Santioni Spirits | Cocktails to Indulge Now, Atone Later  
**What it is:** Ready-to-pour cocktails brand  
**Description meta:** Choose pleasure with Santioni Spirits: where intentional indulgence meets effortless enjoyment. Refined, ready-to-pour cocktails to help you savor the moment.

## 1. Stack and architecture
- Code signals (string matches in the shipped files, so a library may be only mentioned, not used): Lottie, Sanity CMS, MSDF text
- Payload in archive: 20.6 MB across 0 JS files (0 KB), 0 CSS files (28 KB of CSS incl. inline)
- Asset mix: .png x60, .bin x41, .json x14, .jpg x8, .woff2 x4, .otf x3, .woff x3, .html x2

## 2. Colour

| Token | Value | Role |
|---|---|---|
| red | #c82924 | brand red / CTA |
| ink | #121212 | page and text |
| charcoal | #1d1d1d | surface |
| white | #ffffff | text on dark |
| grey | #cccccc | secondary |
| mid-grey | #666666 | muted |

Dark ink with a single saturated red. Tagline: "Cocktails to Indulge Now, Atone Later" (art: indulgenowatonelater.json, "chill your spirit" carousel).

## 3. Typography

Charles Rosie (script/display), GT Era Text Light (200, body), PP Nikkei Maru Regular and Ultrabold 800 (chunky labels). 12px/15px UI, 70px+ display; tracking .005em; `--line-margin`/`--line-padding` tune split-text line boxes.

Measured from CSS:

| Property | Values |
|---|---|
| @font-face families | Charles Rosie Regular, GT-Era-Text-Light, PPNikkeiMaru-Regular, PPNikkeiMaru-Ultrabold |
| Most-used font-size | 12px, 15px, 70px, 0, 1rem, calc(38.8889vw - 81.6667px) |
| Line-height | 1, 1.2, 1.5, .8 |
| Letter-spacing | .005em, .05em |
| Text-transform | uppercase (5), none (2) |

## 4. Layout, spacing, shape

Hydra scene (`UIL_ID: santioni`, Hydrax 1.1.20), scenes in `uil.*.json` (270 KB). `--inset: 1.5rem`, breakpoints 390 / 768 / 1280 / 1920px. A `--loader-per` variable drives the preloader percentage. Radii 4px and 50%.

Measured from CSS:

| Property | Values |
|---|---|
| border-radius | 4px, 50%, 2em, 3px, 2px |
| @media widths | 390px, 1920px, 1280px, 768px, 767px, 320px |
| max-width values | 767px, 1279px, 959px, 1024px |
| box-shadow | 0 2px #000 |
| mix-blend-mode | difference |

## 5. Motion

Glass and liquid materials (`glass-diffuse`, `glass-specular`, `glass-shadow`, `liquid.json`), SDF carousel text (`carousel1-sdf`), blue-noise dithering (`bluenoise.jpg`), animated character `saint-idle-3.bin`, story assets.

Measured from CSS:

| Property | Values |
|---|---|
| durations | .1s, .3s, .4s, .2s |

## 6. Components and structure

Bottle/label glass playground, SDF carousel, character idle animation, split-text, retailer list (empty in this build), Instagram + privacy links.

## 7. Voice

Cheeky indulgence: "Choose pleasure ... intentional indulgence meets effortless enjoyment."

## 8. How to recreate this design

1. Use red only for the brand moment; everything else near-black.
2. Pair a script display with a chunky rounded label face.
3. Render bottles as glass with specular + shadow textures and blue-noise dithering.
4. Drive the loader percentage with a CSS variable.

## 9. Provenance and limits

Everything above comes from reading the shipped source of the clone (CSS, HTML, JS strings, asset names and data files). Pixel output, WebGL shader results and runtime-only styles were not rendered, so visual claims about 3D scenes are inferred from asset names, config keys and library calls. Brand names, fonts and artwork belong to their owners; this file documents design decisions only and ships no assets.
