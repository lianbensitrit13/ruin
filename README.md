# Gaza ruins — 10 low-poly models

Ten destroyed 1–3 storey concrete-frame buildings, built on the 10 most common building footprint types (traced from the footprint survey: rectangle 44%, square 29%, L 10%, strip, T, stepped, U, Z, complex, arc). Each model is **at most 500 triangles**, textured, model only (no surrounding rubble).

![preview](preview.png)

| # | Footprint | Area m² | Floors | Triangles |
|---|---|---|---|---|
| 01 | מלבן · Rectangle | 152 | 2 | 435 |
| 02 | ריבוע · Square | 160 | 2 | 425 |
| 03 | צורת L · L-shape | 175 | 2 | 462 |
| 04 | רצועה · Strip | 72 | 1 | 347 |
| 05 | צורת T · T-shape | 222 | 3 | 327 |
| 06 | מדורג · Stepped (10 corners) | 287 | 2 | 333 |
| 07 | U / ח · U-shape | 848 | 2 | 445 |
| 08 | Z / מדרגה · Z / step | 217 | 2 | 486 |
| 09 | מורכב · Complex (16 corners) | 411 | 3 | 400 |
| 10 | קשת/אלכסון · Arc / diagonal | 345 | 1 | 372 |

## Formats

| Folder | Format | Notes |
|---|---|---|
| `flt/` | OpenFlight (.flt) | **Z-up**, metres. Textures next to each file, referenced by relative name. |
| `obj/` | Wavefront OBJ + MTL | **Y-up**, metres. Textures next to each file. |
| `glb/` | glTF binary | Y-up, metres, textures embedded (with normal maps). |

- Origin: centre of the footprint, ground at 0. Footprint orientation as in the survey.
- Textures: seamless AI-generated materials (floor debris, cast concrete, block wall with plaster, burnt concrete, spalled ceiling) plus an alpha-cut rebar texture (PNG).
- Wall panels and rebar cards are single planes meant to be rendered double-sided.
