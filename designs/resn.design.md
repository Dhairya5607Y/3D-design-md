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
