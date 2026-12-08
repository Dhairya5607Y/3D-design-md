---
name: Lusion
slug: lusion
source_url: https://lusion.co/
kind: Award-winning 3D & interactive web studio
language: en
derived_from: static source code of an archived clone (HTML, CSS, JS, asset manifest)
---

# Lusion - design.md

> White, electric-blue and lime studio site: huge 8vw uppercase headlines, 20px radii, a 12-column grid with 2vw gaps.

**Site:** https://lusion.co/  
**Title:** Lusion - Award Winning 3D and Interactive Web Studio  
**What it is:** Award-winning 3D & interactive web studio  
**Description meta:** We design and produce 3D visual storytelling, immersive websites, and interactive digital experiences that help brands stand out online.

## 1. Stack and architecture
- Code signals (string matches in the shipped files, so a library may be only mentioned, not used): three.js, Astro, WebGPU, Postprocessing, Howler/WebAudio
- Payload in archive: 6.0 MB across 1 JS files (1.2 MB), 1 CSS files (88 KB of CSS incl. inline)
- Asset mix: .buf x19, .png x17, .webp x7, .woff2 x6, .woff x6, .json x3, .svg x3, .jpg x3

## 2. Colour

| Token | Value | Role |
|---|---|---|
| white | #ffffff | page |
| off-white | #f0f1fa | tinted surface / text on dark |
| dark-white | #e4e6ef | dividers |
| black | #000000 | ink |
| blue | #1a2ffb | brand blue |
| header-blue | #0016ec | header accent |
| dark-blue | #071bdf | pressed blue |
| green | #c1ff00 | lime highlight |
| red | #ff4c41 | warm accent |
| purple | #8832f7 | accent |
| grey-blue | #2b2e3a | dark surface |
| error | #e90000 | error |

Variables: `--color-*` palette plus per-project overrides (`--project-details-bg`, `-highlight`, `-btn-bg`, `-btn-text`, `-icon-bg`) so each case study re-skins from five variables. Header colour is its own pair (`--header-color`, `--header-text-color`).

## 3. Typography

Aeonik (Regular, Italic, Medium) for everything; IBM Plex Mono and a custom LusionMono for tags. Headlines in vw (8vw, 4vw, 2.7vw), uppercase, line-height 1 to 1.15, tracking -.02em; body 1em at 1.4. Small caps labels with .0975em-.125em tracking.

Measured from CSS:

| Property | Values |
|---|---|
| @font-face families | Aeonik, IBMPlexMono, LusionMono |
| Most-used font-size | 1em, .875em, 1.25em, 8vw, .75em, clamp(.875rem,1vw,2rem) |
| Line-height | 1.4, 1, 1em, 1.15 |
| Letter-spacing | -.02em, -.01em, .0975em, .125em |
| Text-transform | uppercase (28), none (1) |

## 4. Layout, spacing, shape

`--grid-gap: 2vw`, `--grid-space` = (100% - 11 gaps)/12, `--base-padding-x: max(5vw,40px)`, `--base-padding-y: clamp(30px,4vw,50px)`, `--global-border-radius: 20px`. Main breakpoint 812px (130 rules), then 1000/560/480/380px. Soft card shadow `0 6px 10px #0000000a, 0 2px 4px #0000000a`.

Measured from CSS:

| Property | Values |
|---|---|
| border-radius | 100%, 100px, .625em, 6.25em, 15px |
| @media widths | 812px, 1000px, 560px, 380px, 480px, 400px |
| max-width values | 812px, 1000px, 560px, 380px |
| box-shadow | 0 6px 10px #0000000a,0 2px 4px #0000000a ; none |

## 5. Motion

Two house curves: cubic-bezier(.4,0,.1,1) and (.35,0,0,1), 32 uses each, at .3s/.4s/.5s; 3s for ambient. Keyframes: `arrow-animation`, `text-animation`. Hover = arrow slides out and in.

Measured from CSS:

| Property | Values |
|---|---|
| cubic-bezier | cubic-bezier(.4,0,.1,1), cubic-bezier(.35,0,0,1), cubic-bezier(.1,0,.1,1), cubic-bezier(.4,0,0,1), cubic-bezier(.16,1,.3,1) |
| durations | .4s, .5s, .3s, 3s, .1s, .2s |
| @keyframes | arrow-animation, text-animation |

## 6. Components and structure

Menu overlay (Home, About us, Projects, Labs, Contact), "Let's talk" pill, featured work with tag lines (AR · development · 3d), newsletter, R&D link to labs.lusion.co, Vimeo project embeds.

Heading outline found in the HTML:

- h3: Subscribe to our newsletter
- h1: We create 3D visual storytelling and interactive web experiences that help brands stand out
- h4: Bold Ideas, Brought to Life
- h2: We combine design, motion, 3D, and development to create digital experiences that feel visually striking and t
- h4: Featured Work

Navigation / link labels: Home Home | About us About us | Projects Projects | Labs Labs | Our Approach | AR • development • 3d Soda Experience | See all projects | Twitter / X | Instagram | Linkedin | hello@lusion.co | business@lusion.co

## 7. Voice

Bold and plain: "Bold Ideas, Brought to Life." "We create 3D visual storytelling and interactive web experiences that help brands stand out."

## 8. How to recreate this design

1. 12-column grid with 2vw gaps and 20px radius cards.
2. Set headlines in vw and uppercase; keep body in em.
3. Use blue for structure and lime only as a tiny highlight.
4. Per-case-study palette through five CSS variables.

## 9. Provenance and limits

Everything above comes from reading the shipped source of the clone (CSS, HTML, JS strings, asset names and data files). Pixel output, WebGL shader results and runtime-only styles were not rendered, so visual claims about 3D scenes are inferred from asset names, config keys and library calls. Brand names, fonts and artwork belong to their owners; this file documents design decisions only and ships no assets.
