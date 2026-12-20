# Icon Pair

**Plan, draw, and maintain a consistent UI icon family in Figma.** Icon Pair is a skill and a practical construction spec, not a stock icon pack. It connects metaphor selection, vector construction, reusable Outline/Flat variants, and visual QA.

![Original preview: Search, Document and Forward, in Outline and Flat](examples/starter.svg)

## Start here

1. Read the [skill](skills/icon-ui/SKILL.md) and pick an approved Figma file or a blank scratch file.
2. Reuse what the file already has. If the family is new, start with the [24-unit construction spec](docs/construction.md).
3. Make one editable component pair and run the [Figma checklist](docs/figma-workflow.md). The [starter example](examples/README.md) is a short exercise.

**Prompt:** “Use Icon Pair for a calendar-confirmation action. Reuse the icon grid, prefix, and paint variable in this file. Build one Outline/Flat component set in the scratch section, and check its meaning at 16 and 24 px. Don’t publish the library or export files.”

Use the Markdown directly, or in your own Codex workspace carry the full repository layout so the skill's relative references stay available. See the [Codex skill installation reference](https://developers.openai.com/api/reference/cli#installation). The skill describes a Figma workflow; it does not grant editor access or permission to publish a library.

The published display name is **Icon Pair**. The skill identifier remains `icon-ui` for compatibility.

## What this repository includes

- [Skill](skills/icon-ui/SKILL.md): inventory, metaphor, pair construction, and QA.
- [Construction spec](docs/construction.md): grid, stroke, spacing, booleans, and RTL.
- [Figma workflow](docs/figma-workflow.md): components, semantic paint, and acceptance checks.
- [Maintenance and roadmap](MAINTAINING.md): versioning, evidence, and release gates.

**Status:** Public documentation and original illustrative examples. No released Figma plugin, production icon set, or live Figma compatibility claim. No open-source license has been selected; public visibility is not a license grant. See [GitHub’s licensing guidance](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository).

Icon Pair is independent of Figma and Iconly. No third-party icon path data, client files, or proprietary fonts are included.
