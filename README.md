# Gaza ruins — 10 low-poly models

Ten destroyed 1–3 storey concrete-frame buildings on footprints typical of the Gaza Strip, each **at most 500 triangles**, textured.

![preview](preview.png)

| # | Footprint | Floors | Triangles |
|---|---|---|---|
| 01 | בית משפחה מרובע | 2 | 484 |
| 02 | בית מוארך | 3 | 350 |
| 03 | בית בצורת L | 2 | 454 |
| 04 | בית עם חנויות בקומת הקרקע | 3 | 490 |
| 05 | בית במחנה פליטים | 1 | 228 |
| 06 | בית צר בין קירות | 2 | 454 |
| 07 | מגרש פינתי טרפזי | 3 | 334 |
| 08 | בית עם חצר פנימית | 1 | 456 |
| 09 | בית עם פינה קטומה | 2 | 439 |
| 10 | בית בצורת T | 1 | 402 |

## Formats

| Folder | Format | Notes |
|---|---|---|
| `flt/` | OpenFlight (.flt) | **Z-up**, metres. Textures next to each file, referenced by relative name. |
| `obj/` | Wavefront OBJ + MTL | **Y-up**, metres. Textures next to each file. |
| `glb/` | glTF binary | Y-up, metres, textures embedded (with normal maps). |

- Origin: centre of the building's footprint, ground at 0.
- Textures: seamless AI-generated materials (floor debris, cast concrete, block wall with plaster, burnt concrete, spalled ceiling) plus an alpha-cut rebar texture (PNG).
- Some wall panels and rebar cards are single planes meant to be rendered double-sided.
