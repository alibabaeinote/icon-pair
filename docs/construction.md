# Construction spec

These defaults apply to **new families**. Existing, coherent systems take precedence.

| Item | Default |
| --- | --- |
| Frame | 24 × 24 for each variant; no visible frame fill |
| Keyline | Nominal centerline live area x/y 2–22; a 1.5 round stroke may extend to x/y 1.25–22.75. Judge containment on painted bounds, not only path coords. |
| Outline | 1.5 stroke, round caps and joins, no fill; retain editable stroke geometry |
| Flat | Filled vector silhouettes and intentional cutouts; no raster layer and no visual dependence on a white fill |
| Corners | Soft geometry. Where a custom cubic corner is needed, start with a handle ratio around 0.6; tune optically, not per icon at random. |
| Gaps | Start at 1.5 units visible clear space between separate Outline strokes, and 0.75 between Flat parts; review at actual size. |
| Detail | Aim for three or fewer interior marks; recognizable silhouette comes first. |
| Paint | One semantic icon color. In Figma bind strokes/fills to the target file’s existing color variable if available. |

## Building consistent families

- Keep a shared base for related icons and reuse modifier size and placement. If the modifier makes a crowded icon, reduce detail before reducing the stroke.
- Use practical archetypes: container + glyph, silhouette, base + modifier, line-only, or pair of objects. Name the task or object, not the shape used to draw it.
- Outline and Flat should convey the same action and have similar optical weight. Line-only icons may look the same in both variants. An automated stroke expansion is a starting point, not the Flat design.
- Boolean operations are order-dependent. Union intersecting parts before cutting them out of a silhouette to prevent pinholes. A divider that meets a container’s edge should not recreate round caps outside the Flat silhouette. Cut holes and gaps with actual negative space, not a backing color.
- Mirror relationship cues when meaning changes with reading direction, such as Back/Forward or reply. Do not mirror search, clocks, checkmarks, media playback, numerals, or logos simply because a layout is RTL. Review directional behavior in context.

Visual language is informed by the soft, rounded feel of Iconly Light. This is a separate workflow, not an official Iconly distribution. Do not copy upstream path data, redistribute assets, or imply affiliation.
