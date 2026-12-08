---
name: 14islands
slug: 14islands
source_url: https://www.14islands.com/
kind: Design & technology agency
language: en
derived_from: static source code of an archived clone (HTML, CSS, JS, asset manifest)
---

# 14islands - design.md

> Premium editorial agency site: big tight sans headlines, switchable page themes, calm 1s transitions.

**Site:** https://www.14islands.com/  
**Title:** 14islands | Creative design &amp; technology agency  
**What it is:** Design & technology agency  
**Description meta:** We're a nimble team of designers and developers crafting premium products, brands, and experiences — with offices in Stockholm and Reykjavík.

## 1. Stack and architecture
- Code signals (string matches in the shipped files, so a library may be only mentioned, not used): three.js, React, Next.js, Hydra/Active Theory engine, Sanity CMS
- Payload in archive: 84.1 MB across 14 JS files (2.6 MB), 3 CSS files (102 KB of CSS incl. inline)
- Asset mix: .png x17, .js x14, .jpg x6, .woff x5, .woff2 x3, .css x3, .json x2, .html x2

## 2. Colour

| Token | Value | Role |
|---|---|---|
| white | #ffffff | default theme background |
| background | #f2f2f2 | soft page background |
| sand | #eae5df | warm theme background |
| sand-highlight | #a59d92 | sand-theme highlight text |
| almost-black | #070707 | dark theme background / ink |
| grey-highlight-dark | #797979 | muted text on light |
| grey-highlight-light | #a2a2a9 | muted text on dark |
| aila-purple | #a5a9fd | case-study accent (Aila) |
| aila-yellow | #ffca6b | case-study accent (Aila) |
| aila-grey | #1f1f1f | case-study surface |

Pages swap a `--theme-background / --theme-color / --theme-highlight-color` trio (white, background, sand, almost-black). Always drive colour through these three variables so a section can flip theme without restyling children.

## 3. Typography

Display: AftenScreen (regular + italic). UI/body: BentonSans. Fallback: Inter. Headlines use very tight tracking (-0.04em to -0.05em) at line-height 1. Menu items are rendered both as words and as letter-spaced character spans ("W o r k") for the split-text hover/reveal effect.

Measured from CSS:

| Property | Values |
|---|---|
| @font-face families | AftenScreen, AftenScreenItalic, BentonSans, Inter |
| Most-used font-size | .8101851852vw, 0.9375rem, 1.25rem, 0.875rem, var(--tweet-header-font-size), .9375rem |
| Line-height | 1.25rem, 1, 1rem, .8 |
| Letter-spacing | -.04em, -.05em, normal, inherit |
| Text-transform | uppercase (3) |

## 4. Layout, spacing, shape

Fluid, vw-based system: `--gap` is 0.5787vw (a 1/172.8 slice of a 1728 design width), radii are .289vw (min .3125rem) and pills are 9999px. Single breakpoint family at 900px (desktop above, mobile at 899px) plus 600/1400 tweaks.

Measured from CSS:

| Property | Values |
|---|---|
| border-radius | .2893518519vw, 9999px, max(.3125rem,.2893518519vw), 12px, 5px |
| @media widths | 900px, 899px, 600px, 1400px |
| max-width values | 899px, 550px, 20px, 64.7569444444vw |
| box-shadow | inset 0 0 2px rgb(0 0 0/3%) |
| backdrop-filter | blur(4px) |

## 5. Motion

Long and slow: 1s is the dominant duration (58 uses), 0.5s secondary, 0.2s for micro hover. Easings: cubic-bezier(0.66,0,0.34,1) for movement, (0.215,0.61,0.355,1) easeOutCubic for entrances. CSS-module keyframes: drawAnimation/undrawAnimation (SVG line draw), fadeInAndUp, fadeIn. Dialogs (Book, Careers) draw their borders in.

Measured from CSS:

| Property | Values |
|---|---|
| cubic-bezier | cubic-bezier(0.66,0,0.34,1), cubic-bezier(0.55,0.055,0.675,0.19), cubic-bezier(0.215,0.61,0.355,1), cubic-bezier(0.645,0.045,0.355,1), cubic-bezier(0.6,0.04,0.98,0.335) |
| durations | 1s, .5s, .2s, .3s, 1.2s, 1.25s |
| @keyframes | BookDialog_drawAnimation___BQ4_, BookDialog_fadeInAndUp___qv04, BookDialog_fadeIn___IhLx, BookDialog_undrawAnimation___lBZn, CareersList_drawAnimation__V_hlx, CareersList_fadeInAndUp__IqJiA, CareersList_fadeIn__z4Y0N, CareersList_undrawAnimation__a0QEY, CaseStudiesGrid_drawAnimation__zsyea, CaseStudiesGrid_fadeInAndUp__ambNU |

Accessibility signals: respects prefers-reduced-motion, has prefers-color-scheme rules.

## 6. Components and structure

Full-screen menu overlay (Work, Services, Culture, Journal, AI, Contact); project cards with client + sector labels (Cartier Luxury, Xtend Health Health Tech...); booking dialog; careers list; embedded tweet cards (ignore the --tweet-* variables, they belong to a third-party embed).

Heading outline found in the HTML:

- h1: We harness design, engineering, and AI to craft digital brands that stand out and deliver results.
- h2: D i g i t a l P r o d u c t s f r o m v i s i o n t o l a u n c h
- h2: Cartier Luxury
- h2: Cogent AI Technologies
- h2: Multiply Business Solutions
- h2: Xtend Health Health Tech
- h2: Metanova Bio Tech
- h2: Sweeply Hospitality
- h2: Breakthrough Energy Sustainability
- h2: Tally Business Solutions

Navigation / link labels: Work | Services | Culture | Journal | AI | Contact | W o r k | S e r v i c e s | C u l t u r e | J o u r n a l | A I | C o n t a c t

## 7. Voice

Confident, plain, outcome-driven. "We harness design, engineering, and AI to craft digital brands that stand out." Sector tags follow client names.

## 8. How to recreate this design

1. Use one grotesk at huge size with -0.04em tracking; never add secondary display fonts.
2. Switch themes per section through the three theme variables, not per-component colours.
3. Keep transitions at 1s with the (0.66,0,0.34,1) curve; reserve 0.2s for hover.
4. Use vw-based gap and radius so the layout scales continuously between 900px and ultra-wide.

## 9. Provenance and limits

Everything above comes from reading the shipped source of the clone (CSS, HTML, JS strings, asset names and data files). Pixel output, WebGL shader results and runtime-only styles were not rendered, so visual claims about 3D scenes are inferred from asset names, config keys and library calls. Brand names, fonts and artwork belong to their owners; this file documents design decisions only and ships no assets.
