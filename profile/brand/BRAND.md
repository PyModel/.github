# PyModel brand system

Identity guidelines for PyModel. One idea carries the system: think first, then code. The visuals stay dark, precise, and quiet; the refined prism and its teal, blue, and violet faces do the talking.

## The mark

The refined prism: an elongated, asymmetric hexagonal silhouette (126 by 150 design units) split into three flat faces by transparent seams. Teal holds the upper left plane, blue the right plane, and violet the lower plane.

- Clear space: at least one sixth of the visible symbol height on all sides.
- Size: standard artwork at 32 px high and above; the kit's micro artwork at 16 to 31 px.
- Seams stay transparent and show the surface beneath. Never fill them with a fixed shape.
- Flat color is canonical. Do not recolor, rotate, outline, or redraw the faces.

Source of truth: the PyModel 01 Refined Prism kit (version 1.0.0). In this repo: `icon.svg` (vector), `icon-1024.png` and `icon-512.png` (raster).

## The wordmark

"PyModel", capital P and capital M, set in Poppins Bold with tight tracking. Lettering is outlined, so no font install is needed. White (`#FFFFFF`) on dark surfaces, black (`#000000`) on light, navy (`#03143D`) as an optional secondary. Never all lowercase, never letterspaced, never in a serif.

## Color

| Token | Hex | Role |
| --- | --- | --- |
| Teal | `#00D9B5` | Upper left plane. Eyebrows, prompts, live indicators. |
| Blue | `#2594FB` | Right plane. Primary actions, links, carets. |
| Violet | `#7554E8` | Lower plane. Highlights. |
| Ink | `#0B0C10` | Backgrounds. The default dark surface. |
| White | `#FFFFFF` | Wordmark and lettering on ink. |
| Black | `#000000` | Wordmark and one-color artwork on light. |
| Navy | `#03143D` | Optional secondary wordmark. |

Rules: ink is the ground, the wordmark is the figure, and the three face colors are accents that repeat across a surface rather than compete on it. Never wash them over a background as a gradient.

## Typography

| Use | Face |
| --- | --- |
| Display and headings | Poppins Bold |
| Body | Poppins Regular |
| Code, labels, eyebrows | SF Mono or the platform monospace |

Eyebrow labels are uppercase monospace with wide tracking, in teal. Body text stays sentence case. No italic display type.

## Voice

Professional, technical, and direct. Claims are specific, verifiable, and free of filler. The tagline is "Think first, then code." Write sentences a reviewer would sign off on.

## Applications

- Org profile banner: `banner.svg` (animated SVG, safe in GitHub's image sandbox)
- App and favicon: `icon.svg`, `icon-1024.png`, `icon-512.png`
- Identity board: `brand-kit.svg`, `brand-kit-3200.png` (the kit's identity sheet)
- Terminal motifs use the real product: `pythinker review`, a teal chevron prompt, and a blue block caret.

## Do and don't

Do: hold negative space, repeat one accent per surface, keep motion under a second and reduced-motion safe.

Don't: gradient text on headings, emoji in brand surfaces, em dashes in copy, more than one loud panel per layout.
