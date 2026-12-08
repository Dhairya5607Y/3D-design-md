---
name: Byotone
slug: byotone
source_url: https://byotone.com/
kind: Live frequency / sound-bath experiences
language: en
derived_from: static source code of an archived clone (HTML, CSS, JS, asset manifest)
---

# Byotone - design.md

> Calm dark wellness site: lowercase-feeling General Sans, mono labels, orbiting pastel "frequency" colours, chapter navigation A to H.

**Site:** https://byotone.com/  
**Title:** Live Frequency Baths · Byotōne  
**What it is:** Live frequency / sound-bath experiences  
**Description meta:** The sound bath, reimagined. We create modern live somatic experiences designed to move your body out of stress and overwhelm, into calm and focus.

## 1. Stack and architecture
- Code signals (string matches in the shipped files, so a library may be only mentioned, not used): Lenis smooth scroll, Astro, Hydra/Active Theory engine, Howler/WebAudio, Sanity CMS
- Payload in archive: 7.6 MB across 63 JS files (1.7 MB), 16 CSS files (188 KB of CSS incl. inline)
- Asset mix: .js x63, .jpg x51, .css x16, .mp3 x6, .woff2 x5, .png x4, .json x2, .svg x2

## 2. Colour

| Token | Value | Role |
|---|---|---|
| bg | #191a1e | page background (theme-color) |
| black | #000000 | deep surfaces |
| white | #ffffff | text |
| periwinkle | #a2a7ff | frequency accent |
| aqua | #89eefa | frequency accent |
| mint | #acffce | frequency accent |
| butter | #ffe990 | frequency accent |
| pink | #f4a2c3 | frequency accent |
| red | #e72942 | alert / record accent |

Dark. Glass/tint layers are built from white at 6% and 10% (`--bg: var(--color-white-6)`, `--bg-hover: var(--color-white-10)`). The five pastel accents are used as a rotating set, one per "frequency".

## 3. Typography

Titles: General Sans variable (weight axis 1-999, with italic). Labels and chapter markers: Space Mono (400/700) and Montiac Mono, always uppercase, tracking .1em. Sizes are rem steps: .75, .875, 1, 1.125, 1.5.

Measured from CSS:

| Property | Values |
|---|---|
| @font-face families | General Sans, Montiac Mono, Space Mono |
| Most-used font-size | 1.125rem, .875rem, .75rem, 1.5rem, 1rem, 2em |
| Line-height | 1, 1.1, 1.25, 1.3 |
| Letter-spacing | .1em |
| Text-transform | uppercase (26) |

## 4. Layout, spacing, shape

Spacing tokens `--space-xs/sm/md/lg/xl` = 16/24/48/80/120px; `--margin-side` 16px; container max 1800px. Page is split into lettered chapters: A Intro, B Concept, C Benefits, D The science, E Testimonials, F Services, G FAQ, H Contact. Pills use 100vh radius, circles 100%.

Measured from CSS:

| Property | Values |
|---|---|
| border-radius | 100%, 100vh, 50%, 8px, 4px |
| max-width values | 320px, 480px, 96px, 400px |
| box-shadow | 0 1px 0 var(--color-accent) ; 0 0 0 4px rgb(from var(--color-red) r g b / 25%) |
| backdrop-filter | blur(8px), none |

## 5. Motion

Trigonometry in CSS: `--angle`, `--x = cos(angle)`, `--y = sin(angle)`, `--depth`, `--size` drive orbiting items (keyframes `chapter-orbit`). Others: `dash-travel`, `deck-fade`, `deck-lift`, `phone-in`, `scroll-arrow`. Easings: (.165,.84,.44,1), (.76,0,.24,1), (.33,1,.68,1); durations .3s/.5s/.75s; `--mix-speed` 1.1s for colour mixing.

Measured from CSS:

| Property | Values |
|---|---|
| cubic-bezier | cubic-bezier(.165,.84,.44,1), cubic-bezier(.76,0,.24,1), cubic-bezier(.33,1,.68,1), cubic-bezier(.785,.135,.15,.86) |
| durations | .3s, .5s, .75s, .25s, .2s, 2.5s |
| @keyframes | chapter-orbit, dash-travel, deck-fade, deck-lift, phone-in, scroll-arrow, shadow-in, svelte-1kw4huw-bars-wave, svelte-1syzybw-sound-wave, svelte-1v3qra8-float-drift |

Accessibility signals: respects prefers-reduced-motion, uses CSS scroll/view timelines.

## 6. Components and structure

Chapter index, sound-enable prompt ("We recommend enabling sound"), testimonial deck, FAQ accordion, session cards, orbit chips.

Heading outline found in the HTML:

- h1: Your nervous system is overloaded It’s time to regulate it
- h2: A regulator for your nervous system
- h2: What to expect
- h2: We are all harmonic beings
- h2: Real voices, real shifts
- h2: Sound for body and space
- h2: Questions, answered
- h2: Send us your signal

Navigation / link labels: Skip to content | Byotōne | A | B | C | D | E | F | G | H | Sessions | About

## 7. Voice

Soft and somatic: "Your nervous system is overloaded. It's time to regulate it."

## 8. How to recreate this design

1. Keep a dark neutral and let the five pastels carry meaning, one per frequency.
2. Pair a humanist sans with an uppercase mono for every label.
3. Drive orbit/3D feel from CSS custom properties with cos()/sin() instead of JS.
4. Ask for sound explicitly before playing audio.

## 9. Provenance and limits

Everything above comes from reading the shipped source of the clone (CSS, HTML, JS strings, asset names and data files). Pixel output, WebGL shader results and runtime-only styles were not rendered, so visual claims about 3D scenes are inferred from asset names, config keys and library calls. Brand names, fonts and artwork belong to their owners; this file documents design decisions only and ships no assets.
