# Contributing to CCF Conference Skills

🎉 Thank you for making conference writing better for everyone!

This guide covers how to contribute **new skills** and **LaTeX templates** to the repository.

---

## Table of Contents

- [Contributing Skills](#-contributing-skills)
  - [Skill Structure](#skill-structure)
  - [Required Sections](#required-sections)
  - [Writing Style Guidelines](#writing-style-guidelines)
  - [Example: AAAI Skill](#example-aaai-skill)
- [Contributing Templates](#-contributing-templates)
  - [Template Requirements](#template-requirements)
  - [Verification Checklist](#verification-checklist)
- [Submitting a Pull Request](#-submitting-a-pull-request)
- [Quality Standards](#-quality-standards)
- [Reporting Issues](#-reporting-issues)

---

## Contributing Skills

### Skill Structure

Each skill lives in its own folder under `ccf-conference-skills/` and contains at minimum:

```
ccf-conference-skills/
└── <conference-slug>/
    └── SKILL.md          # The skill file
```

The `<conference-slug>` should be the **lowercase abbreviation** of the conference (e.g., `aaai`, `neurips`, `ccs`, `osdi`).

### Required Sections

Every skill **must** include these sections:

| Section | Purpose |
|---|---|
| **Conference Info** | Official name, year, website URL, CCF class, publisher |
| **LaTeX Setup** | `\documentclass`, `\usepackage`, style files, class options |
| **Page Limits** | Main paper, references, appendix, supplementary limits |
| **Anonymity Rules** | Double-blind, open review, or single-blind — and how to comply |
| **Submission Metadata** | pdfinfo blocks, author fields, conference info blocks |
| **Reference Format** | BibTeX style, citation commands, bibliography setup |
| **Writing Conventions** | Formatting quirks reviewers expect |
| **Camera-Ready Checklist** | DOI, ISBN, copyright blocks, page numbers, PDF/A |
| **Common Pitfalls** | Desk-rejection risks specific to this venue |

### Writing Style Guidelines

- **Be concrete, not vague.** Say "8 pages excluding references" not "a reasonable number of pages."
- **Include actual code blocks** for LaTeX commands — don't just describe them.
- **Flag gotchas explicitly.** If there's a specific mistake that gets papers rejected, call it out in a warning box.
- **Keep it updated.** If the conference changes its style file, update the skill within 48 hours of the change being announced.
- **Cite sources.** Link to the official call-for-papers, author guidelines, and Overleaf template.

### Example: AAAI Skill

```markdown
# AAAI Conference Skill

> Skill for preparing AAAI 2026 submissions with proper formatting,
> anonymity handling, and camera-ready preparation.

## Conference Info

| Field | Value |
|---|---|
| Full Name | AAAI Conference on Artificial Intelligence |
| Year | 2026 (AAAI-26) |
| Website | https://aaai.org/conference/aaai/aaai-26 |
| Submission | https://cmt3.research.microsoft.com/AAAI-26 |
| CCF Class | A |
| Publisher | AAAI |
| Review | Double-blind |

## LaTeX Setup

Use the official AAAI 2026 LaTeX style files.

```latex
\documentclass[letterpaper]{aaai26}
\usepackage{aaai26}
\usepackage{times}
\usepackage{helvet}
\usepackage{courier}
\usepackage{natbib}
```

> ⚠️ **Important:** Do NOT use `aasp`, `amsmath`, or `amssymb` — they conflict with the AAAI style.

## Page Limits

| Component | Limit |
|---|---|
| Main Paper | 7 pages + 1 page for references |
| Appendix | Submitted separately (not counted) |
| Supplementary | Submitted separately (not counted) |

## Anonymity Rules

AAAI uses **double-blind** review. Authors must anonymize:

- Author names and affiliations
- Acknowledgements (remove or defer to camera-ready)
- Self-citations that reveal identity (use "we previously showed" instead of "[author names] 2025")
- PDF metadata (set author/creator fields)

## Submission Metadata

Include this block in your LaTeX preamble:

```latex
% PDF metadata (remove for camera-ready)
\usepackage{ifpdf}
\ifpdf
  \pdfinfo{
    /Title (Your Paper Title)
    /Author (Anonymous)
    /Subject (AAAI-26 Submission)
  }
\fi
```

## Reference Format

Use `aaai2026.bst` with natbib:

```latex
\bibliographystyle{aaai2026}
\bibliography{references}
```

## Camera-Ready Checklist

- [ ] Expand to 8 pages + references
- [ ] Add author names and affiliations
- [ ] Add acknowledgements
- [ ] Add AAAI copyright block (provided in author kit)
- [ ] Verify page numbers start at 1
- [ ] Generate PDF/A-compliant PDF
```

---

## Contributing Templates

### Template Requirements

All LaTeX templates must meet the following criteria:

1. **Official source** — Downloaded from the conference's official website, Overleaf, or the publisher's repository. Community-contributed templates must clearly indicate their source.
2. **Verified compilable** — The template compiles without errors using a standard TeX distribution (TeX Live 2024+ or Overleaf 2024+).
3. **Complete** — Includes all required files: `.cls`, `.sty`, `.bst`, and a minimal `.tex` example.
4. **Named correctly** — Use the conference year in the folder name (e.g., `NeurIPS/`, `CVPR/2026/`) to avoid confusion between editions.

### Template Folder Structure

```
ccf-latex-templates/
└── <CONFERENCE>/
    ├── conference2026.tex      # Main template
    ├── conference2026.sty     # Style file (if separate from cls)
    ├── conference2026.cls     # Class file (if applicable)
    ├── conference2026.bst     # Bibliography style
    ├── references.bib         # Example references
    └── README.md              # Conference-specific notes
```

### Verification Checklist

Before submitting a template, confirm:

- [ ] The `.tex` file compiles with `pdflatex` + `bibtex` (or `biber`)
- [ ] Page dimensions match the conference requirements
- [ ] The bibliography style matches the conference's citation format
- [ ] The class file loads without missing package errors
- [ ] Font warnings (if any) are non-fatal
- [ ] The template has been tested on Overleaf (link to the tested project if public)

---

## Submitting a Pull Request

### PR Title Format

Use the following prefixes:

| Prefix | Use Case |
|---|---|
| `feat:` | New skill or template |
| `fix:` | Bug fix in an existing skill or template |
| `update:` | Updating a skill/template for a new conference year |
| `docs:` | Documentation-only changes |
| `refactor:` | Restructuring, renaming, or reorganizing |

**Examples:**

```
feat: add ECCV 2026 writing skill
update: refresh AAAI 2026 skill to aaai2026.sty v1.3
fix: correct NeurIPS page limit (was 8, should be 9)
docs: add submission metadata section to CVPR skill
```

### PR Description Template

When opening a PR, use this template:

```markdown
## Summary

<!-- 2-3 sentences describing what this PR adds or changes -->

## Changes

- [ ] Added new skill: `ccf-conference-skills/<slug>/SKILL.md`
- [ ] Added new template: `ccf-latex-templates/<CONFERENCE>/`
- [ ] Updated existing skill for 2026
- [ ] Fixed incorrect information in skill/template
- [ ] Other (describe below)

## Verification

- [ ] Template compiles without errors
- [ ] Skill has all required sections
- [ ] Information matches the official conference website
- [ ] Links to official sources are included

## Screenshots / Preview

<!-- If the change is visual or affects formatting, include a preview -->

## Related Issues

<!-- Link to any related issues: Closes #123 -->
```

### Review Checklist

Maintainers will verify:

- [ ] Skill has all required sections (LaTeX setup, page limits, anonymity, etc.)
- [ ] Template is from an official or verified community source
- [ ] Information is accurate and matches the latest conference guidelines
- [ ] No broken links
- [ ] Consistent formatting with other skills/templates in the repo
- [ ] PR title follows the convention above

---

## Quality Standards

### Do

- **Be precise.** Specific page counts, exact package names, exact URLs.
- **Cite sources.** Every skill should link to the official CFP or author guidelines.
- **Test templates.** A broken template is worse than no template.
- **Keep skills focused.** One skill per conference. Don't bundle venues together.
- **Update proactively.** When a conference releases new style files, update the skill within 48 hours.

### Don't

- **Don't guess.** If you're unsure about a rule (e.g., page limits), mark it as `TBD — verify with official CFP` and open an issue.
- **Don't include personal paper files.** Your `.tex`, `.bib`, or figures have no place in this repo.
- **Don't duplicate templates.** If a conference uses the same publisher template as another (e.g., both use ACM acmart), symlink or reference the shared template rather than duplicating files.
- **Don't change formatting mid-pr.** Keep skill formatting consistent with existing skills in the repo.

---

## Reporting Issues

Found a mistake in a skill or template? Open an issue and include:

1. **The conference and specific section** affected
2. **What the current (incorrect) information is**
3. **A link to the official source** showing the correct information
4. **Your proposed fix** (optional, but appreciated)

---

<div align="center">

**Thank you for helping researchers submit with confidence.**

</div>
