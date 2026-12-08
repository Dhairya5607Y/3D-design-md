---
name: Fauna Robotics
slug: fauna
source_url: https://faunarobotics.com/
kind: Humanoid robot platform (Sprout)
language: en
derived_from: static source code of an archived clone (HTML, CSS, JS, asset manifest)
---

# Fauna Robotics - design.md

> Friendly hardware brand on Webflow: warm cream and near-black red, rounded 2rem cards, orange accent.

**Site:** https://faunarobotics.com/  
**Title:** Fauna Robotics | Capable, Safe, Fun Robots for Everyone  
**What it is:** Humanoid robot platform (Sprout)  
**Description meta:** Fauna Robotics builds capable, safe, and fun robots for everyone. Meet Sprout, a humanoid platform for developers, enterprises, and researchers—shipping today.

## 1. Stack and architecture
- Code signals (string matches in the shipped files, so a library may be only mentioned, not used): GSAP, Rive, Webflow, Hydra/Active Theory engine, Howler/WebAudio, Splide carousel, jQuery
- Payload in archive: 45.9 MB across 10 JS files (632 KB), 1 CSS files (191 KB of CSS incl. inline)
- Asset mix: .webp x21, .riv x15, .svg x12, .mp4 x12, .js x10, .avif x4, .json x2, .html x2

## 2. Colour

| Token | Value | Role |
|---|---|---|
| white-900 | #f8f0e3 | warm off-white text/background |
| black-900 | #180102 | red-tinted black ink |
| cream | #ece4d7 | surface |
| orange | #f16b46 | primary accent / CTA |
| brown | #473e31 | dark neutral |
| ink-20 | #18010233 | hairline borders (20% alpha) |
| white | #ffffff | cards |
| grey-ddd | #dddddd | dividers |

Webflow variable naming: `--white--900`, `--black--900`, plus `--sizes--*` and `--paddings--padding-*` scales (4, 6, 8, 10, 12, 16, 20, 24, 28, 32, 40, 56, 64px with rem twins). Links use `--links--text-color: var(--black--900)`.

## 3. Typography

Display: ABC Maxi (700). Text: Matter (400/500/600). Line-height 100% for headings, tight tracking -.0625rem / -.03125rem. Sizes 12-24px, mostly 14 and 18px.

Measured from CSS:

| Property | Values |
|---|---|
| @font-face families | ABC Maxi, Matter, webflow-icons |
| Most-used font-size | 14px, 18px, 1rem, .875rem, 24px, .75rem |
| Line-height | 100%, 20px, inherit, 18px |
| Letter-spacing | -.0625rem, -.03125rem, unset, normal |
| Text-transform | none (3), uppercase (2), unset (1) |

## 4. Layout, spacing, shape

Webflow breakpoints: 991 / 767 / 479px. Big radii: 2rem (18 uses), 1.5rem (12), 100% circles. Three audience cards: For developers, For enterprises, For researchers.

Measured from CSS:

| Property | Values |
|---|---|
| border-radius | 2rem, 1.5rem, 100%, 4rem, 2.5rem |
| @media widths | 991px, 479px, 767px, 768px, 1920px, 480px |
| max-width values | 991px, 479px, 767px, 90rem |
| box-shadow | unset ; 0 0 0 1px #0000001a, 0 1px 3px #0000001a |
| backdrop-filter | blur(44px), none |

## 5. Motion

Webflow IX plus GSAP 3.15 and Rive (`rive is not defined` shows the runtime is loaded lazily). Easings: (.47,0,.745,.715), (.25,.46,.45,.94), (.215,.61,.355,1) at .2-.3s. Keyframes: bottom-line/top-line open/close (hamburger), bullet-progress, spin.

Measured from CSS:

| Property | Values |
|---|---|
| cubic-bezier | cubic-bezier(.47,0,.745,.715), cubic-bezier(.25,.46,.45,.94), cubic-bezier(.215,.61,.355,1), cubic-bezier(.55,.085,.68,.53), cubic-bezier(.165,.84,.44,1) |
| durations | .25s, .2s, 0.3s, .3s, 0.4s, .35s |
| @keyframes | bottom-line-close, bottom-line-open, bullet-progress, spin, top-line-close, top-line-open |

## 6. Components and structure

Hero video with Play button, "Trusted by" logo strip, audience cards, technical specifications, press kit, Request Robot CTA, careers and news lists.

Heading outline found in the HTML:

- h1: Capable, safe, fun. Robots for everyone.
- h2: Create new experiences. Shipping today.
- h3: For developers
- h3: For enterprises
- h3: For researchers
- h2: A modern platform for robotics development
- h3: Modular autonomy
- h3: Compliant, capable locomotion
- h3: Whole-body teleoperation
- h3: Safety-first design

Navigation / link labels: Home | Product | Company | Careers | News | Request Robot | More about us | Technical specifications | Technical report | Press kit | YouTube | X (Twitter)

## 7. Voice

Optimistic and concrete: "Capable, safe, fun. Robots for everyone." "Shipping today."

## 8. How to recreate this design

1. Warm cream + red-black instead of pure white/black.
2. Use 2rem radii on every card and pill buttons.
3. One orange for every primary action.
4. Keep motion at 200-300ms with ease-out curves.

## 9. Provenance and limits

Everything above comes from reading the shipped source of the clone (CSS, HTML, JS strings, asset names and data files). Pixel output, WebGL shader results and runtime-only styles were not rendered, so visual claims about 3D scenes are inferred from asset names, config keys and library calls. Brand names, fonts and artwork belong to their owners; this file documents design decisions only and ships no assets.
