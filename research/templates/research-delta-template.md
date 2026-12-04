# Research Delta: {{PROJECT_NAME}}

Status: Draft
Last updated: {{DATE}}
Research: agentic-research v{{VERSION}}

This file localizes the `agentic-research` plugin for this repository. Every
agent and skill in the plugin resolves its paths from here, so the plugin
itself hardcodes no layout. Declare project facts only — durable decisions
belong in ADRs or the design-authority document, not here.

## Paper Type

Type: {{PAPER_TYPE}}

<!-- one of: research-paper | proposal | position-paper | preprint -->
<!-- Determines which agent leads: paper-agent, proposal-agent, or
     position-paper-agent. A repo may hold more than one; name the primary. -->

## The Research

<!-- Captured by /research:establish Step 2a and mirrored into the memory bank.
     If a field says "not captured", fill it in and run /research:audit. -->

**About:** {{ABOUT}}

**Core claim / contribution:** {{CONTRIBUTION}}

**State of the work:** {{WORK_STATE}}
<!-- idea | results in hand | revision | resubmission -->

**Audience:** {{AUDIENCE}}

**Co-authors:** {{COAUTHORS}}

**Builds on:** {{BUILDS_ON}}

## Layout Paths

The paper subtree is fully self-contained: document, sections, figures, scripts
and build output all live under `{{PAPER_DIR}}/`, so it can be moved to another repo
intact and never collides with code at the repo root.

Output included: `latexmk -outdir` funnels the PDF *and* every intermediate into
`{{PAPER_DIR}}/build/`, so nothing is ever written loose beside `main.tex` and no
build directory appears at the repo root. That directory is git-ignored and safe
to delete at any time.

One deliberate exception sits at the repo root: `files/` — source material,
because the code side may draw on it too.

| Field | Value | Where |
|---|---|---|
| Paper Path | `{{PAPER_DIR}}/` | repo root |
| Main Tex | `{{MAIN_TEX}}` | in the paper subtree |
| Bibliography | `{{BIB_PATH}}` | in the paper subtree |
| Figures | `{{PAPER_DIR}}/figures/` | in the paper subtree |
| Scripts | `{{PAPER_DIR}}/scripts/` | in the paper subtree |
| Build Output | `{{PAPER_DIR}}/build/` | in the subtree, git-ignored, derived |
| Construction Path | `{{CONSTRUCTION_DIR}}/` | under `llm/` |
| Memory Bank | `{{MEMORY_BANK_DIR}}/` | under `llm/` |
| Source Material | `files/` | repo root, shared with code |

## Venue

| Field | Value |
|---|---|
| Venue | {{VENUE}} |
| Template | {{LATEX_TEMPLATE}} |
| Template files | {{TEMPLATE_FILES}} |
| Page Limit | {{PAGE_LIMIT}} |
| Page Limit Counts | {{PAGE_LIMIT_SCOPE}} |
| Submission Deadline | {{DEADLINE}} |
| Submission Portal | {{PORTAL}} |
| Anonymised | {{ANONYMOUS}} |

<!-- Not sure yet? Run /research:find-venue. It writes an evidenced shortlist to
     {{CONSTRUCTION_DIR}}/requirements/venues.json (canonical) and
     venue-shortlist.md (mirror), and /research:find-venue --adopt <venue-id>
     fills this table from the chosen record. Leave the rows as placeholders
     until then; a wrong page limit here is worse than a missing one. -->

<!-- Page Limit Counts: "body only" | "including references" | "including appendix" -->
<!-- Template: acmart | IEEEtran | llncs | article | a custom class name.
     Mark it "article (PLACEHOLDER — awaiting <venue> class file)" if the real
     template has not arrived yet; /research:audit reports that every run.
     Template files: where the custom .cls/.sty/.bst live, or "bundled". -->
<!-- Page Limit: an integer, or 0 for no limit. research-checks reads this. -->

## Peer Review

<!-- Used by /research:peer-review. Standards are referenced, not vendored:
     https://github.com/acmsigsoft/EmpiricalStandards. Write "none" for a field
     that does not apply. For a proposal, name the programme's merit criteria
     under Score Scale. -->

| Field | Value |
|---|---|
| Empirical Standard(s) | none |
| Venue Call | none |
| Review Form | none |
| Score Scale | accept-to-reject (generic) |
| Gate | warn |
| Gate Stage | draft |

<!-- Gate: off | warn | required. Default warn. `required` makes the latest
     review set a merge gate; fixing what reviewers found still only warns.
     Gate Stage: outline | draft | camera-ready. Default draft. The latest set
     must be at least this advanced, or the gate fails. -->

**House Style**

<!-- One rule per bullet. Empty by default: ship no house-style rules unless
     the author asks for them. Typical entries are project preferences, not
     universal rules: "no em-dashes", "vary sentence length". -->

## Own Bibliography

Path: {{OWN_BIB}}

<!-- The author's own prior publications, used by originality-agent for the
     self-plagiarism check. A path, or "none". -->

## Governance Composition

Governance delta present: {{HAS_GOVERNANCE}}

<!-- research-checks.mjs looks for `llm/governance/governance-delta.md` first,
     then the legacy `docs/governance-delta.md`, reconciles this field against
     whether one actually exists, and FAILs on a mismatch. If you adopt
     agentic-governance after this repo was scaffolded, set this to yes and run
     /research:audit for the L0 allowlist lines. -->

<!-- If yes, the governance delta is authoritative for the memory-bank and
     roadmap paths, and this file defers to it rather than redeclaring them.
     Add these lines to that delta's L0 allowlist — paper prose is semantic
     work and must never ride the L0 fast track:

       deny {{PAPER_DIR}}/**
       deny {{CONSTRUCTION_DIR}}/design/**
       deny {{CONSTRUCTION_DIR}}/requirements/**
       deny docs/research-delta.md

-->

## Section Word Budgets

<!-- Optional. `./scripts/wordcount.sh` reads "% WORD BUDGET: N" from the top of
     each {{PAPER_DIR}}/sections/*.tex instead of this table; this is the
     planning view. Delete if unused. -->

| Section | Budget |
|---|---|
| Introduction | |
| Related Work | |
| Approach | |
| Evaluation | |
| Discussion | |
| Conclusion | |

## Domain Review Questions

<!-- Added to review-agent's checklist for this project specifically. -->

- Does this ...?

## Related Repos

<!-- Sibling repos: a code repo this paper reports on, a proposal that preceded
     it, the venue's artifact repo. -->
