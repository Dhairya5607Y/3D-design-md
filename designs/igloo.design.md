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
