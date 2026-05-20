## Summary

<!-- 2-3 sentences describing what this PR adds or changes. Be specific: "Adds the AAAI 2026 writing skill" is better than "Updates skills." -->

## Type of Change

- [ ] **New skill** — Added a full writing skill for a conference
- [ ] **New template** — Added verified LaTeX template files for a conference
- [ ] **Yearly refresh** — Updated an existing skill for the new conference year
- [ ] **Bug fix** — Corrected incorrect information in an existing skill or template
- [ ] **Documentation** — README, contributing guide, or other docs only
- [ ] **Other** — (describe below)

## Changes

### For Skills

<!-- If this PR adds or modifies a skill, fill in this section -->

| Field | Value |
|---|---|
| Conference | <!-- e.g., AAAI --> |
| CCF Class | <!-- A / B / C --> |
| Category | <!-- e.g., AI, Security, Systems --> |
| Publisher | <!-- e.g., AAAI, ACM, IEEE --> |
| Skill Path | `ccf-conference-skills/<slug>/SKILL.md` |

- [ ] All required sections are present (LaTeX Setup, Page Limits, Anonymity, etc.)
- [ ] LaTeX commands are provided as actual code blocks (not just described in text)
- [ ] Information matches the official conference website / CFP
- [ ] Links to official sources are included
- [ ] Desk-rejection pitfalls are called out explicitly

### For Templates

<!-- If this PR adds or modifies a template, fill in this section -->

| Field | Value |
|---|---|
| Conference | <!-- e.g., NeurIPS --> |
| Template Path | `ccf-latex-templates/<CONFERENCE>/` |
| Source | <!-- Official conference website / Overleaf / Community (link) --> |

- [ ] Template compiles without errors (`pdflatex` + `bibtex` / `biber`)
- [ ] Tested on Overleaf (attach link if public)
- [ ] All required files are included (`.tex`, `.sty`/`.cls`, `.bst`, example `.tex`)
- [ ] No missing packages or broken references
- [ ] Consistent with other templates in the repo

## Verification

- [ ] I have verified all page limits, style file names, and documentclass commands against the official conference website
- [ ] I have compiled the template locally or tested it on Overleaf
- [ ] All external links are working and point to the correct official pages
- [ ] The skill/template follows the formatting conventions of existing entries in the repo

## Screenshots / Preview

<!-- For visual changes, paste before/after screenshots or rendered markdown preview -->

---

## Related Issues

<!-- Link any related issues: Closes #123, Fixes #456 -->

---

## Notes for Reviewers

<!-- Anything you want the maintainer to know — known limitations, edge cases, pending updates, etc. -->
