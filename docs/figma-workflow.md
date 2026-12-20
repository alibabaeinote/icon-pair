# Figma workflow and acceptance checks

## From brief to component

1. **Inspect first.** Find the existing icon library, related components, semantic icon color, and approved destination. Confirm edit access. If the name already exists, prefer reuse or a clearly scoped extension.
2. **Sketch a small test family.** Try a line-only icon, a silhouette with a knockout, and an object with a modifier. Inspect at use size before scaling the set.
3. **Build editable vectors.** In a blank Figma Design file or the agreed scratch section, draw two 24 × 24 frames. Keep Outline strokes editable. Use vector booleans or editable flattened geometry for Flat if needed. Importing an original SVG is fine only if its geometry stays editable; inspect the resulting layers. Avoid image fills.
4. **Make variants.** Convert each frame into a component and combine them. Use a single `Style` property with values `Outline` and `Flat`. Match the target library’s prefix or use `icon/<name>`. Reuse the semantic paint variable if it exists. Place the new sets in a clearly named section without shifting existing content.
5. **Prove the handoff.** Insert an instance into a scratch UI and swap Outline/Flat. Confirm that alignment and silhouette meaning survive. Leave a short status note: tested size(s), variant count, target section, and any unverified behavior.

## QA before sharing

| Test | Pass condition |
| --- | --- |
| Legibility | At 16/20/24 px the intended metaphor reads and is distinguishable from nearby icons. |
| Geometry | At high zoom, no pinholes, stray caps, missing gaps, or off-center modifiers. |
| Component | Two style values per icon; a swapped instance retains a 24 × 24 frame. |
| Paint | One appropriate semantic color; Flat cutouts work on dark and light backgrounds. |
| RTL | Mirror the direction-dependent case and compare a neutral icon that must not mirror. |
| Editability | Native vectors/booleans, no screenshot, no raster. No orphan nodes outside the new section. |
| Export | Only on request: spot-check SVG sizing, currentColor where intended, vector paths and rendering. |

Manual workflow is the documented route. This repository does **not** ship a verified synthetic builder, distributable Figma plugin, or a full icon pack. If later adding automation, prototype in a blank file using the [official Figma Plugin quickstart](https://developers.figma.com/docs/plugins/plugin-quickstart-guide/) rather than assuming app-console globals. Require explicit target selection, a no-change preview, an undoable batch, and no credentials, uploads or library publication by default.
