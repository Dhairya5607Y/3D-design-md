---
name: makemepulse
slug: makemepulse
source_url: https://www.makemepulse.com/
kind: Global creative studio (France)
language: en
derived_from: static source code of an archived clone (HTML, CSS, JS, asset manifest)
---

# makemepulse - design.md

> Dark premium studio site with violet pulse accent, Biotif body and Beatrice Display Light headlines.

**Site:** https://www.makemepulse.com/  
**Title:** makemepulse — Global Creative Studio  
**What it is:** Global creative studio (France)  
**Description meta:** Global creative studio crafting standout digital platforms and immersive experiences. We combine strategic design with technical excellence to deliver innovative solutions.

## 1. Stack and architecture
- Code signals (string matches in the shipped files, so a library may be only mentioned, not used): three.js, GSAP, Lenis smooth scroll, Lottie, Nuxt/Vue, Draco geometry, Hydra/Active Theory engine, Howler/WebAudio
- Payload in archive: 62.6 MB across 157 JS files (2.2 MB), 39 CSS files (251 KB of CSS incl. inline)
- Asset mix: .jpg x530, .png x213, .js x157, .css x39, .webp x16, .jpeg x7, .json x6, .woff2 x6

## 2. Colour

| Token | Value | Role |
|---|---|---|
| black | #000000 | page |
| near-black | #0f0f0f | surface |
| white | #ffffff | text |
| off-white | #f2f2f2 | light sections |
| grey | #bcbec0 | secondary text |
| light-grey | #e3e3e3 | borders on light |
| slate | #a0aec0 | tertiary |
| violet | #896fff | pulse accent |
| coral | #ea6161 | alert / hot accent |
| mid-grey | #7a7a7a | muted |

Alternating black and off-white sections; violet #896fff appears sparingly on hover/active states.

## 3. Typography

Biotif (300/400/500/700 + italic) for UI and body at .9375rem/1.5rem; Beatrice Display Light (300) for large headings (2.75rem, 3.5rem at line-height 3.5rem). Labels: .6875rem uppercase, tracking .06em; body tracking -.01em.

Measured from CSS:

| Property | Values |
|---|---|
| @font-face families | Beatrice Display, Biotif |
| Most-used font-size | .9375rem, 1.125rem, .6875rem, 2.75rem, 1.625rem, 3.5rem |
| Line-height | 1.5rem, 2rem, 3.5rem, 1rem |
| Letter-spacing | -.01em, 0, .06em, -.02em |
| Text-transform | uppercase (33), none (2), lowercase (2) |

## 4. Layout, spacing, shape

Pill radius 9999px, circles 50%, 1rem cards. Sections: Home, Case studies, What we do, Who we are, News, Contact; showreel and "We also do games" block; YouTube Playables promo.

Measured from CSS:

| Property | Values |
|---|---|
| border-radius | 9999px, 50%, 1rem, 10px, 0 |
| max-width values | 50rem, 60rem, 30rem, 20rem |
| box-shadow | var(--tw-inset-shadow),var(--tw-inset-ring-shadow),var(--tw-ring-offset-shadow),var(--tw-r ; 0 0 8rem #896fff80,0 0 4rem #896fff80 |
| backdrop-filter | var(--tw-backdrop-blur,) var(--tw-backdrop-brightness,) var(--tw-backdrop-contrast,) var(--tw-backdrop-grayscale,) var(--tw-backdrop-hue-rotate,) var(--tw-backdrop-invert,) var(--tw-backdrop-opacity,) var(--tw-backdrop-saturate,) var(--tw-backdrop-sepia,), blur(18px) |
| mix-blend-mode | overlay |

## 5. Motion

Easings (.4,0,.2,1), (.66,0,.34,1), (.26,1,.48,1); durations .15s hover, .3s, .333s. Keyframes: `css-intro-fade-in`, `css-intro-scale-in`, `process-steps-drop`, `process-steps-fade`, `process-steps-fade-down`, `process-steps-rise` (staggered process list).

Measured from CSS:

| Property | Values |
|---|---|
| cubic-bezier | cubic-bezier(.4,0,.2,1), cubic-bezier(.66,0,.34,1), cubic-bezier(.26,1,.48,1), cubic-bezier(.65,0,.35,1), cubic-bezier(.22,.76,.36,1) |
| durations | .15s, .3s, .333333s, .666667s, 0s, .5s |
| @keyframes | css-intro-fade-in, css-intro-scale-in, process-steps-drop, process-steps-fade, process-steps-fade-down, process-steps-rise, spinner-scale, spinner-translate |

Accessibility signals: respects prefers-reduced-motion.

## 6. Components and structure

Case-study cards with client + descriptor ("Brunello Cucinelli - Human-Centred AI E-commerce"), showreel, process steps, news list, social links opening in new tab, skip-to-content link.

Heading outline found in the HTML:

- h1: global creative studio
- h2: Brunello Cucinelli - Human-Centred AI E-commerce
- h2: Airelles Careers Website
- h2: McDonald’s Rösti Fall
- h2: Showreel
- h2: We also do games.
- h2: News
- h3: Make your next launch playable: custom YouTube Playables by makemeplay
- h3: A new careers website for Airelles
- h3: Light in the darkness: powerful XR experience illuminates a Holocaust survivor’s story

Navigation / link labels: Skip to content | Home | Case studies | What we do | Who we are | News | Contact | LinkedIn (opens in a new tab) | Instagram (opens in a new tab) | X (opens in a new tab) | Behance (opens in a new tab) | See all our projects

## 7. Voice

Lowercase studio name, direct: "global creative studio"; "We combine strategic design with technical excellence to deliver innovative solutions."

## 8. How to recreate this design

1. Black base, one violet accent.
2. Light display face for headings, regular grotesk for UI.
3. Pill buttons and circular icon buttons only.
4. Stagger process steps with rise/drop keyframes.

## 9. Provenance and limits

Everything above comes from reading the shipped source of the clone (CSS, HTML, JS strings, asset names and data files). Pixel output, WebGL shader results and runtime-only styles were not rendered, so visual claims about 3D scenes are inferred from asset names, config keys and library calls. Brand names, fonts and artwork belong to their owners; this file documents design decisions only and ships no assets.
