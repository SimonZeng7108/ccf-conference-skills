# CCF Conference Skills

<div align="center">

<img src="paper_accept.png" width="260" alt="CCF Conference Skills — AI Writing Toolkit for Academic Conferences" />

![CCF-A](https://img.shields.io/badge/CCF-A-38bdf8?style=flat-square&labelColor=1e293b)
![CCF-B](https://img.shields.io/badge/CCF-B-818cf8?style=flat-square&labelColor=1e293b)
![CCF-C](https://img.shields.io/badge/CCF-C-a78bfa?style=flat-square&labelColor=1e293b)
![109 Skills](https://img.shields.io/badge/-109%20Skills-34d399?style=flat-square&labelColor=1e293b)
![115+ Templates](https://img.shields.io/badge/-115%2B%20Templates-fbbf24?style=flat-square&labelColor=1e293b)
![428 Conferences](https://img.shields.io/badge/-428%20Conferences-f472b6?style=flat-square&labelColor=1e293b)

**The AI-native writing toolkit for CCF-recommended conferences.** Every venue has its own quirks — page limits, anonymity rules, reference formats, camera-ready gotchas. This repo packages that knowledge into Cursor Agent Skills so your AI assistant always knows how to write for your target conference.

**[Skills](#available-skills) · [Quick Start](#quick-start) · [All Conferences](ccf-conference-list.md) · [Templates](ccf-latex-templates/README.md) · [Contributing](CONTRIBUTING.md) · [中文版](README_zh.md)**

</div>

---

## Available Skills

| Domain | Conferences | CCF | Skills |
|---|---|---|---|
| AI / ML | AAAI, NeurIPS, ICML, ICLR, CVPR, ICCV, ECCV, IJCAI, ACL, EMNLP, NAACL, COLING, MICCAI | A / B | 13 skills |
| Security | CCS, S&P, USENIX Security, NDSS, Eurocrypt, CHES, Crypto, RAID | A / B | 8 skills |
| Systems | OSDI, SOSP, Eurosys, OOPSLA, PLDI, POPL, ICFP, ASPLOS, VEE, ISSTA, FSE | A | 11 skills |
| Networks | NSDI, SIGCOMM, IMC, INFOCOM, HotNets, CoNEXT, SenSys | A | 7 skills |
| Architecture | ISCA, MICRO, HPCA, ASPLOS, PPoPP, SC, ICS, RTAS | A | 8 skills |
| Databases | VLDB, SIGMOD, ICDE, PODS, SIGIR, WSDM, CIKM | A / B | 7 skills |
| HCI / Graphics | CHI, UIST, SIGGRAPH, VR, ICME, ICASSP | A / B | 6 skills |
| Software Engineering | ICSE, ESEM (ASE), ICPC, ISSTA | A / B | 4 skills |
| Other CS | TCC, LICS, STOC, FOCS, SOCG, SIGKDD, ICDM | A / B / C | 44 skills |

> [!NOTE]
> **109 skills total** across CCF-A/B/C. Find all conferences and skills in the [conference catalog](ccf-conference-list.md).

### Key Differences at a Glance

| | AAAI | NeurIPS | ICML | CVPR | CCS | OSDI |
|---|---|---|---|---|---|---|
| Pages | 7+1 ref | 9 | 12 | 8 | 16 | 14 |
| Review | Double-blind | Open | Double-blind | Double-blind | Double-blind | Open |
| Publisher | AAAI | MIT Press | ACM | CVF/IEEE | ACM | USENIX |
| Bibliography | AAAI style | natbib | ACM style | IEEE style | ACM style | USENIX style |

---

## Quick Start

**1. Find your conference** in the [catalog](ccf-conference-list.md) — skills are marked with ✅.

**2. Ask Cursor to use the skill:**

```
Use the AAAI skill to help me format my paper for AAAI 2026 submission.
```

**3. Copy the template:**

```bash
cp -r ccf-latex-templates/AAAI ./my-paper/
```

Each skill covers: LaTeX setup, page limits, anonymity rules, submission metadata, reference formatting, writing conventions, and camera-ready checklist.

---

## How It Works

Your AI assistant doesn't just know LaTeX — it knows the **specific conference** you're targeting.

```
You:
  "Use the AAAI skill to help me format my paper."

Cursor (with skill loaded):
  → Knows AAAI uses aaai2026 documentclass
  → Knows 7-page limit + 1 reference page
  → Knows double-blind requires \def\aaaianonymous{true}
  → Knows Times/helvet/courier fonts are mandatory
  → Knows natbib citation commands (\citet, \shortcite)
  → Knows forbidden packages (authblk, hyperref, geometry...)
  → Knows camera-ready requires removing anonymity flag
  → Knows figures must be .jpg/.png/.pdf (no .eps)
```

Without the skill, your AI gives generic advice. With the skill, it gives **AAAI-specific** advice — the kind that prevents desk rejections.

---

## Skill Content — What Each Skill Contains

Here's a peek at what a skill actually looks like (AAAI shown):

### Document Setup

```latex
% Switch between modes:
% Uncomment for anonymous submission:
% \def\aaaianonymous{true}

\ifdefined\aaaianonymous
    \usepackage[submission]{aaai2026}
\else
    \usepackage{aaai2026}
\fi

% REQUIRED fonts (DO NOT CHANGE):
\usepackage{times}
\usepackage{helvet}
\usepackage{courier}
\usepackage[hyphens]{url}
\usepackage{graphicx}
\urlstyle{rm}
\def\UrlFont{\rm}

% REQUIRED (no options):
\usepackage{natbib}
\usepackage{caption}
\frenchspacing
```

### Submission vs Camera-Ready Mode

```latex
% TO SUBMIT: add this line
\def\aaaianonymous{true}

% TO CAMERA-READY: comment it out
% \def\aaaianonymous{true}   % ← comment this
```

### Reference Formatting

```latex
% In preamble:
\usepackage{natbib}  % NO options

% Citation commands:
\citet{key}         % (Author Year)
\shortcite{key}     % (Year)
\citeauthor{key}    % Author
\citeyear{key}      % Year

% In anonymous mode, self-cite in third person:
% ✅ "Smith et al. showed that..."
% ❌ "We showed that..." (reveals your identity)
```

### Figure Placement

```latex
\begin{figure}[t]
\centering
\includegraphics[width=0.9\linewidth]{figure}
\caption{Figure caption here (9pt minimum, Roman font).}
\label{fig:example}
\end{figure}
```

### Camera-Ready Checklist

| Step | Action |
|---|---|
| 1 | Comment out `\def\aaaianonymous{true}` |
| 2 | Fill in full author names and affiliations |
| 3 | Add `\begin{links}` with code/dataset URLs |
| 4 | Sign AAAI copyright form |
| 5 | Submit as single `.tex` (no `\input` for sections) |
| 6 | Include `.bib` file separately |

### Forbidden Packages (AAAI will reject your submission if you use these)

```
authblk, balance, color, CJK, float, flushend, fontenc,
fullpage, geometry, grffile, hyperref, navigator,
multicol, nameref, savetrees, setspace, stfloats,
tabu, titlesec, tocbibind, ulem, wrapfig
```

---

## Project Structure

```
ccf-conference-skills/
├── ccf-conference-skills/      # 109 writing skills (one per conference)
├── ccf-latex-templates/        # 115+ conference-specific LaTeX templates
├── ccf-conference-list.md       # 428 conferences (CCF-A/B/C)
└── CONTRIBUTING.md             # How to contribute
```

---

## Supported Platforms

Skills are portable `SKILL.md` files — works with Cursor, Claude Code, Codex, and any AI assistant that supports skills.

| Cursor | Claude Code | Codex | Windsurf |
|---|---|---|---|
| `.cursor/skills/` | `.claude/skills/` | `$CODEX_HOME/skills/` | `.windsurf/skills/` |

---

## Acknowledgements

- [CCF Official Website](https://www.ccf.org.cn/Academic_Evaluation/By_category/) — CCF-recommended conference list (7th Ed., 2026)
- [Research-Paper-Writing-Skills](https://github.com/Master-cai/Research-Paper-Writing-Skills) — ML/CV/NLP paper writing skills from Prof. Peng Sida
- [Anthropic Skills](https://github.com/anthropics/skills) — Skill creation framework

Conference templates sourced from official conference websites and publisher repositories.

---

<div align="center">

**Made for researchers, by researchers.** May your papers be accepted.

[English](README.md) · [中文](README_zh.md)

<img src="writing_paper.jpeg" width="240" alt="Writing Paper" />

</div>
