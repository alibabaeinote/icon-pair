# Maintaining Icon Pair

- Keep `skills/icon-ui/SKILL.md` concise. Put stable geometry in the construction spec and editor-specific steps in the workflow. Do not turn a single client’s naming or fonts into a global requirement.
- A proposed change needs: the user problem, before/after on the starter cases, 16/20/24 px checks, affected tokens or naming, and an RTL fix/no-change explanation. Record the Figma platform tested and any unresolved limitations.
- Treat changes to grid, default stroke, variant property or public naming as potentially breaking. Keep the existing contract unless there is a migration note and a compatible transition. Do not overwrite or prune a live library as part of testing.
- Keep an Unreleased change log. Release only after a blank-file Figma smoke test (one pair created, swapped, painted), a no-duplicate extension test, and review of links, third-party rights, and the intended license. State which platform was tested. Do not imply support for all tools from one successful run.
- Before any publishing change, review the staged diff for secrets, local paths, private file links, client work, proprietary fonts and borrowed SVG paths. File bug reports using an original reproduction rather than customer screenshots or private document links.

## Next milestones

- [ ] Record a repeatable, witnessed Figma smoke test.
- [ ] Grow original fixtures with a crowded modifier, a knock-out crossing, and a 16 px failure case.
- [ ] Decide licensing explicitly before offering third-party reuse or redistribution.
- [ ] Evaluate whether an optional local development plugin is worth maintaining; keep manual use independent.

## Unreleased

- Public workflow, construction spec, an original visual fixture, and a manual QA checklist.
