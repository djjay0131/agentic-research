# agentic-research

Academic writing projects as **installable tooling** instead of a repository you
copy.

Start a paper, proposal, or position paper by installing this plugin once and
running one command in an empty repo. You get the writing agents, a compiling
LaTeX skeleton for your venue, local build-on-save scripts, a citation matrix
that verifies references are real, and an originality review — without cloning
anyone's template.

## Install

```
/plugin marketplace add djjay0131/agentic-research
/plugin install research@agentic-research
```

Then **restart your Claude Code session** — plugins bind at session start, so
the skills are not available until you do.

### Upgrading

`claude plugin install` does **not** upgrade an installed plugin. It replies
"already installed" and leaves the old version pinned, and there is no
`claude plugin update`. To move to a new version:

```
/plugin uninstall research@agentic-research
/plugin marketplace update agentic-research
/plugin install research@agentic-research
```

and restart the session. Check what you actually have with `/plugin list`
against the `VERSION` file in this repo. **This matters:** v1.0.0 scaffolded
`construction/` and `scripts/` at the repo root; v1.1.0 moved them. Running a
stale copy silently produces the old layout.

### OpenCode

The same skills and agents run under [OpenCode](https://opencode.ai). Clone this
repo and run the installer, which generates OpenCode skills, agents and commands
from the Claude Code plugin (there is one source, not two):

```bash
node research/opencode/install.mjs            # into ~/.config/opencode
node research/opencode/install.mjs --dry-run  # show what it would do
node research/opencode/install.mjs --uninstall
```

Names are prefixed `research-` (OpenCode does not allow `:`), so
`/research:peer-review` is `research-peer-review` there. The installer writes the
absolute plugin path into the generated files, so **re-run it after every
update** of your clone. Details: `research/opencode/README.md`.

### Upgrading a repo that already uses the plugin

```bash
node research/scripts/upgrade.mjs <repo> --dry-run   # what would change
node research/scripts/upgrade.mjs <repo>
```

It adds delta sections and rows the template has and the repo lacks (never
changing a value you set), refreshes plugin-owned scripts, and bumps the pin.
A script you have edited is **kept** and reported, unless you pass `--force`.
`/research:establish` on an existing repo calls this for the mechanical part.

## Use

```
cd my-new-paper
/research:establish
```

**New to this?** [`docs/trial-guide.md`](docs/trial-guide.md) is a 20-minute
self-guided trial written for someone seeing the plugin for the first time —
hand it to a colleague as-is.

It interviews you (paper type, venue, page limit, deadline), writes
`docs/research-delta.md`, scaffolds the layout, installs the build scripts, and
verifies the skeleton compiles. Then:

```bash
./paper/scripts/watch.sh          # rebuild on every save
./paper/scripts/wordcount.sh      # words per section against its budget
./paper/scripts/build.sh          # one-shot -> paper/build/main.pdf
```

## Layout

The paper subtree is fully self-contained — `latexmk -outdir` funnels the PDF
and every intermediate into `paper/build/`, so nothing is written loose beside
`main.tex` and the paper adds exactly one top-level directory:

```
repo/
├── paper/                  # or proposal/ — everything paper-related
│   ├── main.tex
│   ├── sections/           # each with a "% WORD BUDGET: N" header
│   ├── references.bib
│   ├── figures/
│   ├── scripts/            # build, watch, wordcount, arxiv, overleaf, checks
│   └── build/              # PDF + every LaTeX intermediate (git-ignored)
├── llm/
│   ├── construction/       # design/ requirements/ sprints/
│   └── memory_bank/
├── docs/research-delta.md  # the single source of truth for all paths
├── files/                  # source material — shared with the code side
└── src/  tests/            # your code, untouched
```

## What you get

### Skills

| Skill | Does |
|---|---|
| `/research:preflight` | Check the machine and install what's missing |
| `/research:establish` | Scaffold this repo — delta, LaTeX, dirs, scripts, CI |
| `/research:audit` | How far has this repo drifted? What blocks submission? |
| `/research:add-paper <doi\|arxiv\|url>` | Add one verified reference |
| `/research:citation-matrix` | Verify every citation against Crossref / arXiv / OpenAlex |
| `/research:originality-check` | Overlap, self-plagiarism, unverified claims |
| `/research:peer-review` | Independent methods, venue and reader reviews plus a meta-review (advisory) |
| `/research:find-venue` | Find and rank candidate venues, top tier first, with evidence |

### Agents

| Agent | Does |
|---|---|
| `paper-agent` | Research papers — outline, survey, draft, revise, camera-ready |
| `proposal-agent` | Proposals and CFP responses — analyse the call, design, then write |
| `position-paper-agent` | Position and vision papers — thesis, arguments, stress-test |
| `latex-agent` | Compilation, formatting, `.bib` syntax, page counts |
| `citation-agent` | Owns the citation matrix; verifies references are real |
| `originality-agent` | Drafting-hygiene review before you submit |
| `review-agent` | The merge gate |
| `methods-reviewer` | Peer review: is the method sound? |
| `venue-reviewer` | Peer review: is it new, and does it fit the venue? |
| `reader-reviewer` | Peer review: does it land for a reader? |
| `venue-scout` | Finds and ranks candidate venues before one is chosen |
| `memory-agent` | Keeps the memory bank current |

### Peer review

`/research:peer-review` runs three independent reviewers — methods, venue, and
reader — each in a fresh context, then writes a meta-review that only aggregates
them. Reviews are **advisory**: `review-agent` remains the merge gate, and a
human decides what to act on. Methods reviews reference the
[ACM SIGSOFT Empirical Standards](https://github.com/acmsigsoft/EmpiricalStandards)
rather than vendoring the text. Review records live under
`<construction>/reviews/`, never in the paper tree.

The `peer-review` check validates **structure and independence markers only** —
required frontmatter and sections, unique reviewer sessions, no cross-references,
matching `paper_commit`, meta-review coverage, and whether the latest review is
of an older paper tree. It cannot judge review quality.

**As a gate.** Set `Gate` in the delta's Peer Review section to `off`, `warn`
(default) or `required`, and `Gate Stage` to the minimum review stage. With
`required`, the check fails unless a review set exists at or past that stage,
every essential fix in the meta-review's **Dispositions** table has a decision
(`fixed` with a commit, or `wont-fix` / `deferred` with a reason), and the
reviewed commit is on the current branch. A paper changed since its review is
only ever a warning, because fixing what reviewers found changes the paper; when
to re-review is a human call. CI checks the record; it does not generate
reviews, so no API key is involved.

### Choosing a venue

`/research:find-venue` runs the `venue-scout` role: it tallies the venues your
own bibliography already cites, widens the set through DBLP, OpenAlex and
Crossref, then establishes each candidate's tier from a **named external
ranking** (CORE, CCF, Scholar h5-index, Scimago, JCR, or the venue's own
acceptance rate) and each deadline from the **venue's own call page**. A tier
with no source is recorded as `unverified`, never as a guess, and a deadline
that no call confirmed is never written as a date.

Candidates are ordered top tier first, but every row carries a fit verdict, the
honest argument against it, and a feasibility call against the state of the work
and the current page count — so a flagship that would bounce the paper does not
outrank a strong venue that wants it.

Output is two control-plane records under `<construction>/requirements/`:
`venues.json` (canonical) and `venue-shortlist.md` (generated mirror). The
`venues` check validates them when they exist and is silent when they do not.
Nothing is decided for you: `/research:find-venue --adopt <venue-id>` is the
only mode that writes the delta's `## Venue` table, and it refuses an id that
is not in the evidenced shortlist.

This sits upstream of `/research:peer-review` — `venue-reviewer` reviews against
the venue already named in the delta; `venue-scout` helps name it.

### Scripts, installed into your repo

`build.sh` · `watch.sh` · `wordcount.sh` · `arxiv-package.sh` ·
`overleaf-sync.sh` · `research-checks.mjs`

They live in `<paper>/scripts/` and derive their own paths, so a repo using
`proposal/` instead of `paper/` needs no edits.

## The delta

The plugin hardcodes no paths. Each repo carries `docs/research-delta.md`
declaring its own layout, venue, page limit, and deadline; every agent resolves
paths from it. That is what lets one installed copy serve every project — and
what stopped the same six agents from existing in twenty-three near-identical
variants.

## Does this need agentic-governance?

**No.** `agentic-research` is standalone. Installing it alone gives you the full
scaffold — the memory bank included, since that is part of the research layout,
not something inherited from the governance plugin. Nothing in this plugin
requires the other one to be installed.

## Composing with agentic-governance

If the repo also has `docs/governance-delta.md`, `/research:establish` detects
it, defers to it for the memory-bank and roadmap paths, and prints the L0
allowlist denials the paper layout needs:

```
deny paper/**
deny construction/design/**
deny construction/requirements/**
```

Paper prose is semantic work (L1–L3). An L0 fast track that could reach the
draft would let an agent merge writing without human review.

## Before you start

```
/research:preflight
```

Checks for `latexmk`, a TeX distribution, the font packages your venue's class
needs, Node 18+ and `pdfinfo` — then offers to install exactly what is missing,
one approved command at a time. Run it before `/research:establish` and you will
not spend your first twenty minutes guessing at package names.

It recommends **BasicTeX (~100 MB)** over full MacTeX (~5 GB) and installs the
handful of packages that close the gap. Nothing is installed without you saying
yes to that specific command.

## Requirements

- Claude Code
- A TeX distribution with `latexmk` (TeX Live or MacTeX)
- Node 18+ for `research-checks.mjs`

### Document classes

`acmart.cls` (and `ACM-Reference-Format.bst`) ship with this plugin and are
copied into your `paper/` only when `kpsewhich` finds no system install.
`IEEEtran` and `llncs` are not redistributed here:

```bash
sudo tlmgr install ieeetran       # or: apt-get install texlive-publishers
sudo tlmgr install llncs
```

`acmart` also needs a font stack a minimal TeX Live does not ship:

```bash
sudo tlmgr install libertine newtx txfonts inconsolata comment \
                   ncctools preprint totpages environ trimspaces textcase
```

`/research:establish` checks for these and tells you exactly what is missing.

## Honest limitations

`originality-agent` compares your draft against the sources available to it —
files in `files/`, cited works it can retrieve, and your own prior papers. It has
no access to published corpora. **It cannot certify originality.** For a
submission-grade check use iThenticate or your venue's screening tool.

## Licence

MIT
