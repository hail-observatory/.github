# HAIL Observatory monogram

[`hail-observatory-monogram.svg`](hail-observatory-monogram.svg) is an editable
vector reconstruction of the supplied folded-purple HAIL Observatory monogram
reference (a 1254 × 1254 WebP). It retains the square composition, generous
margins, sloped uprights, dark crossbar, lavender return and three detached
triangles.

## Source and editing

The SVG uses the original pixel grid as its coordinate system. Each component
has a descriptive ID and an inline XML comment explaining its geometry and
layering. The drawing consists entirely of filled vector paths and one
background rectangle; it does not depend on raster images or external assets.

| Component | sRGB color |
| --- | --- |
| Warm ivory background | `#F9F3EE` |
| Purple uprights and triangles | `#572A89` |
| Dark purple crossbar | `#3A1A59` |
| Lavender return | `#AE93D7` |

The colors are sampled approximations from the reference, intentionally
flattened to remove raster texture and compression variation. The geometry is
a manual reconstruction, not an exact pixel trace. To export a transparent
logo, remove the rectangle with ID `background` or set its fill to `none`;
the negative-space gaps remain transparent.

The SVG has an accessible title and description. Keep its aspect ratio when
resizing; edit the named paths directly when changing its geometry.

This repository is public; storage here does not grant additional rights to
reuse the artwork. See the repository's [licensing statement](../../README.md#licensing).
