# Assets — Seatbelt Retractor Scene

All PolyHaven textures and the HDRI are **CC0** (public domain).  
PolyHaven was queried via its public API (`api.polyhaven.com`); exact matches for some requested names don't exist on the site, so the closest available substitutes were chosen (see below).

## Folder layout

```
assets/
  textures/steel/        diffuse.jpg  roughness.jpg  normal_gl.png  displacement.jpg
  textures/dark_metal/   diffuse.jpg  roughness.jpg  normal_gl.png  displacement.png
  textures/plastic/      diffuse.jpg  roughness.jpg  normal_gl.png  displacement.png
  textures/fabric/       diffuse.jpg  roughness.jpg  normal_gl.png  displacement.jpg
  textures/asphalt/      diffuse.jpg  roughness.jpg  normal_gl.png  displacement.jpg
  hdri/studio.hdr
  voiceover.wav
  README.md
```

All textures are 2K. Maps are `diffuse` (albedo/base color), `roughness`, `normal_gl` (OpenGL/GX-flipped green channel, as requested), and `displacement` (or height). HDRI is `studio.hdr` (2K HDR).

## Substitutions (exact names not found on PolyHaven)

| Intended use | Requested search | Asset downloaded (PolyHaven) | Notes |
|---|---|---|---|
| Frame (galvanized steel) | "metal plate" / "brushed metal" | `corrugated_iron_02` — Corrugated Iron 02 | Corrugated galvanized iron sheet, metallic. PolyHaven has no flat "brushed steel"; this is the closest galvanized-steel sheet. |
| Gear & pawl (dark scratched metal) | "worn metal" / "scratched metal" | `blue_metal_plate` — Blue Metal Plate | Painted blue steel plate with scuffs + fine scratches. Closest to dark scratched metal. |
| Housing (black plastic / rubber) | "plastic" / "rubber" | `rubber_tiles` — Rubber Tiles | Smooth dark matte rubber. PolyHaven has no "black plastic"; this is the closest dark rubber/plastic-looking surface. |
| Belt (fabric webbing) | "fabric strap" / "canvas" | `denim_fabric_06` — Denim Fabric 06 | Dark, worn, durable twill weave. PolyHaven has no true webbing/canvas strap; this is the closest dark durable woven fabric. |
| Asphalt road | (asphalt) | `asphalt_02` — Asphalt 02 | Weathered grey asphalt road with aggregate. |
| Studio HDRI | "studio" (HDRI) | `wooden_studio_19` | Soft low-contrast studio softbox lighting, 2K HDR. |

## Optional seatbelt retractor model — SKIPPED

No ready-made car seatbelt retractor clearly marked CC0 or CC-BY was found on Sketchfab, so none was downloaded — you said you'd model it yourself if skipped.

Closest related find (NOT a car seatbelt retractor; a fall-protection retracting lifeline):
- **Model:** "Self Retracting Lifeline" by **aixyhpsa**
- **License:** CC Attribution 4.0 (CC-BY) — author must be credited; commercial use allowed
- **Sketchfab link:** https://sketchfab.com/3d-models/249be600d7224b16b42b32ae1cff45e3
- Credit text if used: `Self Retracting Lifeline by aixyhpsa (CC BY 4.0) — https://sketchfab.com/3d-models/249be600d7224b16b42b32ae1cff45e3`

## voiceover.wav

`voiceover.wav` is a 1-second silence placeholder (44.1 kHz, 16-bit, mono). **Replace it with your real voiceover.** It was included so the folder structure matches your layout.

## Credits

All textures & HDRI: PolyHaven (polyhaven.com) — CC0.  
Optional model: see above.
