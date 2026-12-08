---
name: Bizarro
slug: bizar
source_url: https://bizar.ro/
kind: Creative technologist portfolio (Luis Bizarro)
language: en
derived_from: static source code of an archived clone (HTML, CSS, JS, asset manifest)
---

# Bizarro - design.md

> Radical minimum: black screen, one WebGPU canvas, two lines of 14px Inter, project index as text.

**Site:** https://bizar.ro/  
**Title:** Luis Bizarro — Creative Technologist  
**What it is:** Creative technologist portfolio (Luis Bizarro)  
**Description meta:** Luis Bizarro is a Creative Technologist building real-time 3D for the web with WebGL and WebGPU. His work includes Apple, Airbnb, Active Theory, National Design Studio, UNIT9 and independent studios.

## 1. Stack and architecture
- Code signals (string matches in the shipped files, so a library may be only mentioned, not used): Vite, WebGPU, Howler/WebAudio
- Payload in archive: 783 KB across 1 JS files (462 KB), 1 CSS files (5 KB of CSS incl. inline)
- Asset mix: .png x3, .json x2, .svg x2, .html x2, .jpg x1, .css x1, .js x1, .woff2 x1

## 2. Colour

| Token | Value | Role |
|---|---|---|
| black | #000000 | background |
| text | #f2f2f2 | all text |
| text-muted | #f2f2f273 | secondary text (45% alpha) |

Single black theme. No variables, no gradients, no borders. Contrast comes only from #f2f2f2 vs #000 and one 45%-alpha step.

## 3. Typography

Inter variable (100-900) only, 14px/22px body and 13px/20px small, letter-spacing -0.2px. No uppercase, no display size: the hierarchy is carried by position, not scale. The wordmark is an SVG (`bizarro.svg`).

Measured from CSS:

| Property | Values |
|---|---|
| @font-face families | Inter |
| Most-used font-size | 14px, 13px |
| Line-height | 22px, 20px |
| Letter-spacing | -.2px |

## 4. Layout, spacing, shape

Fixed corners: logo top-left, links ("Download for Mac, Windows and Linux.", email) top-right, bio bottom-left, status dots bottom-right. The centre belongs to the canvas. Project list is "Title , Client, Year" entries (e.g. Airbnb Experiences, Apple iPhone 16 Pro).

Measured from CSS:

| Property | Values |
|---|---|
| max-width values | 400px, 325px |

## 5. Motion

Single easing everywhere: cubic-bezier(.19,1,.22,1) (easeOutExpo) at 0.3s / 0.6s / 1.2s; a `bars` keyframe animates the loader/indicator. The page checks for WebGPU and prints "This experience needs WebGPU." as its fallback.

Measured from CSS:

| Property | Values |
|---|---|
| cubic-bezier | cubic-bezier(.19,1,.22,1) |
| durations | .6s, 10ms, 1.2s, .3s, .4s, .9s |
| @keyframes | bars |

Accessibility signals: respects prefers-reduced-motion.

## 6. Components and structure

Corner-anchored text blocks, a text-only project index, a bars loader. Nothing else.

Heading outline found in the HTML:

- h1: Luis Bizarro

Navigation / link labels: WebGPU Toys , Bizarro, 2026 | Age of Learning , Bizarro, 2026 | Gudu Records , Bizarro, 2026 | Norm Law , Bizarro, 2026 | Norm Ai 2026 , Bizarro, 2026 | Expa , Bizarro, 2025 | Zerotrillion , Bizarro, 2025 | Norm Ai 2025 , Bizarro, 2025 | Airbnb Experiences , Airbnb, 2025 | Airbnb Services , Airbnb, 2025 | FWD People , Bizarro, 2025 | Golfzon Social , Bizarro, 2024

## 7. Voice

Third person, factual: "Luis Bizarro is a Creative Technologist. His work includes Apple, Airbnb, Active Theory..."

## 8. How to recreate this design

1. Use a WebGPU canvas and keep every DOM element to 14px Inter.
2. Anchor UI to the four corners and leave the middle empty.
3. Use only easeOutExpo for every transition.
4. Provide an explicit no-WebGPU fallback message.

## 9. Provenance and limits

Everything above comes from reading the shipped source of the clone (CSS, HTML, JS strings, asset names and data files). Pixel output, WebGL shader results and runtime-only styles were not rendered, so visual claims about 3D scenes are inferred from asset names, config keys and library calls. Brand names, fonts and artwork belong to their owners; this file documents design decisions only and ships no assets.
