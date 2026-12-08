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
---
name: Active Theory
slug: activetheory
source_url: https://activetheory.net/
kind: Creative digital experiences studio (since 2012)
language: en
derived_from: static source code of an archived clone (HTML, CSS, JS, asset manifest)
---

# Active Theory - design.md

> A fully WebGL site: the DOM is an empty #Stage; everything is a scene on the studio's own Hydra engine.

**Site:** https://activetheory.net/  
**Title:** Active Theory · Creative Digital Experiences  
**What it is:** Creative digital experiences studio (since 2012)  
**Description meta:** Founded in 2012. We blend story, art & technology as an in-house team of passionate makers. Our industry-leading web toolset consistently delivers award-winning work through quality & performance. 

## 1. Stack and architecture
- Code signals (string matches in the shipped files, so a library may be only mentioned, not used): none detected
- Payload in archive: 158.9 MB across 0 JS files (0 KB), 0 CSS files (2 KB of CSS incl. inline)
- Asset mix: .mp4 x65, .jpg x59, .png x27, .bin x11, .json x6, .woff2 x3, .woff x3, .otf x3

## 2. Colour

| Token | Value | Role |
|---|---|---|
| stage-black | #000000 | page and loader background |
| white | #ffffff | UI text |
| ice | #e5f1ff | cool highlight in scene config |
| sky | #7dc2f0 | scene accent |
| violet | #B38AFF | scene accent |
| magenta-violet | #C64DFF | scene accent |
| neon-magenta | #d600ff | particle/light accent |
| indigo | #422EA3 | deep accent |
| teal | #84C8C3 | scene accent |
| pale-teal | #b4e0e3 | scene accent |

Dark-only. The HTML sets `background:#000` and theme-color #000000. All other colours live in the scene data file `assets/data/uil.*.json` (2,593 keys, ~223 KB) which stores camera positions, FOV, lookAt, lerp speeds and colour uniforms per scene.

## 3. Typography

Single family NB Architekt (Light 300, Regular 400, Bold 700; otf/woff/woff2). Text is drawn by the engine as UI layers, not styled in CSS, so there is almost no CSS (2.3 KB total).

Measured from CSS:

| Property | Values |
|---|---|
| @font-face families | nbarchitekt |

## 4. Layout, spacing, shape

Scene-based, not page-based. Scenes by name in the config: Home (jellyfish + logo), Work, WorkDetail (+Particles), About, Contact, Footer, CleanRoom, TreeScene, JellyfishDemo. Each scene has its own camera block with `position`, `lookAt`, `fov`, `lerpSpeed`, `moveXY` (mouse parallax) and `wobbleStrength`.

Measured from CSS:

| Property | Values |
|---|---|
| border-radius | 10px |

## 5. Motion

Camera lerp and mouse-driven parallax (`moveXY`) are the core motion. Geometry ships as binary buffers (`jellyfish.bin`, `AT_logo.bin`, `spine.bin`, `tree-256.bin`, `bush_instances.bin`). Surfaces are physically based: base colour + MRO + normal maps, RGBM studio IBL, matcap particles, lightmaps for the room.

## 6. Components and structure

Logo as particles, jellyfish hero, room/tree environments, panel carousel (`2x3.bin`), video work thumbnails, safe-area aware UI (`--safe-area-inset-*`).

## 7. Voice

Short, studio-proud: "We blend story, art & technology." Navigation is minimal; the work does the talking.

## 8. How to recreate this design

1. Treat each page as a camera position, not a layout; transition by lerping camera + fov.
2. Keep DOM near-empty; draw type with the engine's own text layer.
3. Use matcap/IBL lighting over real-time lights for cheap, glossy materials.
4. Store every tweakable number in one JSON data file so art direction stays out of code.

## 9. Provenance and limits

Everything above comes from reading the shipped source of the clone (CSS, HTML, JS strings, asset names and data files). Pixel output, WebGL shader results and runtime-only styles were not rendered, so visual claims about 3D scenes are inferred from asset names, config keys and library calls. Brand names, fonts and artwork belong to their owners; this file documents design decisions only and ships no assets.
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
---
name: La fresque Ruinart
slug: fresque
source_url: https://fresque.ruinart.com/
kind: Interactive champagne fresco by Ruinart
language: en
derived_from: static source code of an archived clone (HTML, CSS, JS, asset manifest)
---

# La fresque Ruinart - design.md

> Luxury explorable illustration: Tailwind UI chrome over a huge drawn fresco, gold and olive palette, handwritten Caveat notes.

**Site:** https://fresque.ruinart.com/  
**Title:** La fresque Ruinart  
**What it is:** Interactive champagne fresco by Ruinart  
**Description meta:** Promenez-vous librement dans la fresque dessinée par l

## 1. Stack and architecture
- Code signals (string matches in the shipped files, so a library may be only mentioned, not used): GSAP, Lottie, Vite, Hydra/Active Theory engine
- Payload in archive: 14.4 MB across 50 JS files (1.3 MB), 1 CSS files (59 KB of CSS incl. inline)
- Asset mix: .js x50, .png x33, .woff2 x15, .woff x15, .jpg x14, .json x2, .html x2, .lottie x2

## 2. Colour

| Token | Value | Role |
|---|---|---|
| black | #282823 | rgb(40,40,35) default ink |
| true-black | #000000 | overlays |
| dark-grey | #585852 | secondary ink |
| dark-neige | #f0e8df | warm snow background |
| light-beige | #f8f3ee | page light |
| gold | #c4ab8e | Ruinart gold accent |
| green | #5e6426 | olive green |
| gradient-1 | #e6df96 | gradient start (rgb 230,223,150) |
| gradient-2 | #8c9446 | gradient end (rgb 140,148,70) |
| white | #ffffff | text on art |

Colours are defined as space-separated RGB triplets (`--colors-gold: 196,171,142`) so Tailwind can add alpha: `rgb(var(--colors-gold) / .5)`.

## 3. Typography

Version C Light (300) for UI and titles, Montserrat 400/500 for body and captions, Caveat 400 (handwritten, incl. Cyrillic subsets) for annotations. Hero numerals up to 10rem; line-height 90% to 1.21; tracking 0.

Measured from CSS:

| Property | Values |
|---|---|
| @font-face families | Caveat, Montserrat, Version C |
| Most-used font-size | 10rem, 2rem, .9375rem, .75rem, 1.5rem, 1.75rem |
| Line-height | 1, 1.21, 90%, 97% |
| Letter-spacing | 0em, inherit |
| Text-transform | uppercase (8), none (6) |

## 4. Layout, spacing, shape

Tailwind CSS, one main breakpoint at 1024px. The viewport is a pan/zoom surface over a large illustration ("Promenez-vous librement dans la fresque"). Circles (50%) for markers, pills (9999px) for controls, 1.5rem cards.

Measured from CSS:

| Property | Values |
|---|---|
| border-radius | 50%, 1.5rem, 9999px, inherit |
| @media widths | 1024px |
| max-width values | 94.66666666666667vw, 1.65625rem, 97.22222222222221vw, 6.145833333333333rem |
| box-shadow | var(--tw-ring-offset-shadow),var(--tw-ring-shadow),var(--tw-shadow, 0 0 #0000) ; none |
| mix-blend-mode | overlay, soft-light |

## 5. Motion

Easings: (.5,0,0,1) main, (.88,0,.12,1) for dramatic in/out, (0,0,0,1) for settling. Durations .8s, .5s, .15s. Free-pan inertia plus marker reveals.

Measured from CSS:

| Property | Values |
|---|---|
| cubic-bezier | cubic-bezier(.5,0,0,1), cubic-bezier(.88,0,.12,1), cubic-bezier(0,0,0,1) |
| durations | .8s, .5s, .15s, 1s, 0s, .6s |

## 6. Components and structure

Pan/zoom canvas, numbered hotspots, handwritten annotations, language toggle, chapter overlays.

## 7. Voice

French, poetic, invitation-based ("Promenez-vous librement").

## 8. How to recreate this design

1. Use RGB-triplet variables so alpha can be composed in Tailwind.
2. Gold #c4ab8e is the only accent; olive is for gradients behind art.
3. Use handwritten Caveat only for human annotations.
4. Let the artwork fill the viewport; UI is small pills and circles.

## 9. Provenance and limits

Everything above comes from reading the shipped source of the clone (CSS, HTML, JS strings, asset names and data files). Pixel output, WebGL shader results and runtime-only styles were not rendered, so visual claims about 3D scenes are inferred from asset names, config keys and library calls. Brand names, fonts and artwork belong to their owners; this file documents design decisions only and ships no assets.
---
name: Igloo Inc.
slug: igloo
source_url: https://www.igloo.inc/
kind: Onchain consumer-brand / community company
language: en
derived_from: static source code of an archived clone (HTML, CSS, JS, asset manifest)
---

# Igloo Inc. - design.md

> Icy, cinematic WebGL scroll experience: cold greys and frost blues, mono type, 18 designed sound cues.

**Site:** https://www.igloo.inc/  
**Title:** Igloo Inc.  
**What it is:** Onchain consumer-brand / community company  
**Description meta:** Our mission is to create the largest onchain community, driving the consumer crypto revolution.

## 1. Stack and architecture
- Code signals (string matches in the shipped files, so a library may be only mentioned, not used): three.js, Vite, Draco geometry, KTX2/Basis textures, Postprocessing, Howler/WebAudio, MSDF text
- Payload in archive: 12.8 MB across 9 JS files (2.4 MB), 0 CSS files (0 KB of CSS incl. inline)
- Asset mix: .ktx2 x31, .ogg x18, .js x9, .png x6, .json x2, .html x2, .woff2 x2, .woff x2

## 2. Colour

| Token | Value | Role |
|---|---|---|
| white | #ffffff | UI text |
| frost-1 | #e1e6f1 | ice highlight |
| frost-2 | #d1e3ff | ice tint |
| frost-3 | #c9d0df | ice mid |
| slate-light | #a7b2d6 | blue-grey |
| slate | #a0a5b1 | grey |
| slate-dark | #6a6f7d | muted |
| graphite | #4c4f53 | dark grey |
| indigo-night | #3c3c54 | deep shadow tint |
| black | #000000 | void |

Dark void with glacial lighting. Colour is mostly in textures, not CSS: `caustics`, `frost-datatexture`, `clouds_noise`, `wind_noise`, `bokeh`, `shapes_blurred`, `mosaic`, `floor_color` (all KTX2), plus an EXR cube environment (`cubes_env.exr`).

## 3. Typography

IBM Plex Mono (Regular, Medium) in woff/woff2; text is rendered with MSDF (a dedicated `msdfworker`) inside the 3D scene. Short sentences such as "Scroll down to discover."

## 4. Layout, spacing, shape

No CSS bundle: a single `App3D` module (1.49 MB) on three.js with web workers for audio, bitmap decode, EXR decode and MSDF. Draco geometry decoder under /libs/draco. Scenes: logo, manifesto, particles, shards/circles, room, projects (enter/leave project).

## 5. Motion

GSAP eases (power1-4, expo.out, sine) drive scroll. Post-processing includes selective bloom, god rays and depth of field (circle-of-confusion). Audio is part of the choreography: `enter-project`, `leave-project`, `click-project`, `shard`, `particles`, `circles`, `manifesto`, `wind`, `room`, `music-highq`, UI beeps.

## 6. Components and structure

Logo reveal, manifesto text, particle fields, shard/circle sequences, room scene, project enter/leave transitions, sound toggle.

## 7. Voice

Corporate-mythic: "Our mission is to build the next generation of consumer brands at the intersection of Community, AI, and crypto."

## 8. How to recreate this design

1. Bake colour into KTX2 data textures; keep UI colours to white and cool greys.
2. Decode everything in workers so scroll stays smooth.
3. Give every transition a sound cue.
4. Use selective bloom + DOF sparingly on hero objects only.

## 9. Provenance and limits

Everything above comes from reading the shipped source of the clone (CSS, HTML, JS strings, asset names and data files). Pixel output, WebGL shader results and runtime-only styles were not rendered, so visual claims about 3D scenes are inferred from asset names, config keys and library calls. Brand names, fonts and artwork belong to their owners; this file documents design decisions only and ships no assets.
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
---
name: Resn
slug: resn
source_url: https://resn.co.nz/
kind: Creative digital agency (Wellington NZ)
language: n/a
derived_from: static source code of an archived clone (HTML, CSS, JS, asset manifest)
---

# Resn - design.md

> Almost no DOM or CSS: a RequireJS loader boots an immersive experience; only background and a loading state are in the page.

**Site:** https://resn.co.nz/  
**Title:** Resn - Creative Digital Agency | Ideation, Design, and Development  
**What it is:** Creative digital agency (Wellington NZ)  
**Description meta:** Resn is a creative studio bringing brand, content and digital experiences to life through stories shaped with global brands and emerging innovators.

## 1. Stack and architecture
- Code signals (string matches in the shipped files, so a library may be only mentioned, not used): three.js, Postprocessing, Howler/WebAudio, RequireJS (legacy), jQuery
- Payload in archive: 607 KB across 11 JS files (495 KB), 0 CSS files (1 KB of CSS incl. inline)
- Asset mix: .js x11, .json x2, .html x2, .png x1, .jpg x1

## 2. Colour

| Token | Value | Role |
|---|---|---|
| bg | #121212 | loading / page background |
| theme | #000000 | theme-color |
| panel | #282828 | rgb(40,40,40) panel |
| white | #ffffff | text |

Dark. The HTML carries only the minimal background; the experience paints its own UI. Note: this clone has 17 files and the `Script error ... requirejs` appears because the original loads modules lazily from the network.

## 3. Typography

No @font-face found in the shipped HTML/CSS; fonts are loaded by the JS app (cannot be derived from the static files).

## 4. Layout, spacing, shape

Not derivable from the static files: layout lives in `js/loader.js` (246 KB) and RequireJS modules, plus test scaffolding (mocha).

## 5. Motion

Not derivable statically. The architecture is a legacy AMD/RequireJS app with a custom loader.

## 6. Components and structure

Loader, then application. Treat the clone as a reference for loader architecture rather than visual tokens.

## 7. Voice

"Resn is a creative studio bringing brand, content and digital experiences to life through stories shaped with global brands and emerging innovators."

## 8. How to recreate this design

1. Keep the HTML shell empty and dark; load the experience via a staged loader.
2. Hold UI colours to #121212 / #282828 / #fff.
3. If you need exact tokens, capture them from the live site; this archive does not contain them.

## 9. Provenance and limits

Everything above comes from reading the shipped source of the clone (CSS, HTML, JS strings, asset names and data files). Pixel output, WebGL shader results and runtime-only styles were not rendered, so visual claims about 3D scenes are inferred from asset names, config keys and library calls. Brand names, fonts and artwork belong to their owners; this file documents design decisions only and ships no assets.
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
