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
