---
name: icon-ui
description: Design new UI icons or extend an existing icon family as editable Outline and Flat component variants in Figma. Use for icon inventories, metaphor selection, vector construction, and consistency reviews. Do not use for illustration, logos, or raster-first artwork.
---

# Icon Pair

The source of truth is the **editable Figma component set**. This workflow does not require the Figma MCP server, an external generator, or exported assets.

1. **Understand the job.** Identify the surface, intended meaning, typical display size, directionality, and existing family. Read the file before drawing. For an extension, preserve the existing grid, stroke, naming, and variables rather than imposing a new style.
2. **Choose a metaphor.** Reuse the product’s recognizable convention when it exists. Otherwise compare an object, an abstraction, and a base-plus-modifier approach. Pick the one that reads at actual size and is distinct from neighboring icons.
3. **Construct a pair.** For a new family, default to the [construction spec](../../docs/construction.md): 24 × 24 grid, nominal 2-unit inset, 1.5-unit round stroke, one semantic color. Outline uses editable strokes. Flat uses editable filled geometry and deliberate knockouts, not a bulk fill on all the Outline paths.
4. **Build in Figma.** Use the web or desktop editor and native editable vectors on a scratch page or an approved section. Never move or replace existing components without scope to do so. Use `icon/calendar-check` naming, with `Style=Outline` and `Style=Flat` in one component set. Reuse an existing component prefix and variable when available; otherwise use a local paint and disclose it.
5. **Verify before handoff.** Follow [Figma workflow and QA](../../docs/figma-workflow.md). Inspect both variants at 16, 20, and 24 px, as well as a zoomed geometry view. Check dark/light use when applicable and mirror only directional intent, not every icon.
6. **Report what actually happened.** State the target file or section, what was created or reused, and what was checked. If the editor was not accessible, label the result as a specification or draft, not a completed Figma library. Export SVG or other files only when requested.

For a new family, prove the system with a few representative icons before expanding the inventory. In this repository, the [starter example](../../examples/README.md) is illustrative, not a production library.
