# Design: venue-scout and /research:find-venue

Date: 2026-12-04
Status: Implemented in v1.11.0
Request: "for agentic research we should [have] a role for a conference
expert, whose job it is to find any relevant conference for a given paper,
identifying the top tier conferences first of course" — and, on scope: "when I
say role it could be a new agent and set of skills, and remember we are doing
this as a generic package that can be used by Claude or OpenCode or some other
harness."

## The gap this fills

`venue-reviewer` already exists and is a different job. It reviews the paper as
a program-committee member **of the venue already named in the delta** — "is it
new, and does it fit?" It assumes the venue question is settled.

Nothing in the package helped settle it. The delta's `## Venue` table was
filled by hand at `/research:establish` time, and a repo whose venue was still
open carried placeholders that only `/research:audit` ever mentioned. Venue
selection is the decision that sets the page limit, the template, the anonymity
requirement and the deadline — every field the mechanical checks later enforce —
and it was the one decision with no tooling behind it.

## Decisions

### D1. Named `venue-scout`, not `conference-expert`

The request said "conference expert". The package's vocabulary is **venue**
everywhere: the delta field is `Venue`, the existing reviewer is
`venue-reviewer`, `research-checks` reads `Venue`. More importantly the package
serves four paper types, and for `proposal` the target is a funding programme,
for a journal submission it is a journal, and a workshop is often the right
answer for early work. `conference-expert` would have been wrong for three of
the four and would have needed a second role for the others.

`scout` rather than `selector` or `expert` because the role explicitly does not
choose (D4).

**Overridable.** If Jason prefers `conference-expert`, it is a rename of
`research/agents/venue-scout.md`, its `name:` field, and the five registration
points listed under Registration below. Nothing keys off the name except
`SCOPED_WRITES` in the OpenCode installer.

### D2. Tier is evidence, not recall

Adopted wholesale from `citation-agent`: *a tier is unverified until it has been
read off a named external ranking, and a deadline is unverified until it has
been read off the venue's own call page.* An agent asked which conferences are
top tier will answer fluently from training data, and that answer is worth
nothing — rankings move, and a deadline recalled from a previous cycle is a
fabrication that gets acted on.

Allowed bases: CORE, CCF, Google Scholar h5-index, OpenAlex `summary_stats`,
Scimago SJR, JCR quartile, and the venue's own published acceptance rate. Each
is recorded with `source_url` and `retrieved_on`. Two independent bases is the
standard; one is acceptable; zero means `tier: "unverified"`, which is an
honest outcome and passes the check. A populated `tier` with an empty
`tier_evidence` array is a defect and FAILs.

Aggregator sites are for discovery only and are never a source for a deadline.

### D3. Discovery starts offline, from the bibliography

Step 1 needs no network: tally the `venue` field across
`<construction>/requirements/references.json` (or parse `booktitle`/`journal`
from `<bib>`). The venues a paper's own related work cites are the venues whose
community it is already arguing with, and that tally is recorded per candidate
as `fit.cited_by_our_bib`. It is the strongest fit signal available and it is
fully deterministic, so it is also the whole of the degraded mode for a harness
with no web access.

### D4. It never decides, and it never blocks

`venue-scout` writes no delta, no paper and no memory bank. Only
`/research:find-venue --adopt <venue-id>` touches the delta's `## Venue` table,
and it refuses an id that is not in the evidenced shortlist — so the recorded
venue is always traceable to something that was verified. It also refuses a
`cycle: previous` record without confirmation, and it reports the `anonymity`,
`page-limit` and `template` checks afterwards, because an adoption is the most
common way those three start failing.

Anything genuinely undecidable without the author (travel budget, whether six
weeks is enough, a co-author conflict) goes under **Needs the author** and the
run continues. No `AskUserQuestion`, no blocking prompt — that also keeps the
role portable to harnesses with no equivalent capability.

### D5. Prestige orders the list; fit and feasibility qualify every row

Top tier first, as asked. But each candidate carries `fit.why` (tied to the
delta's Core claim and Audience), `fit.against` (the honest reason a PC member
there might bounce it — a candidate with no `against` has not been thought
about), and `feasibility` (state of the work against the next deadline, current
page count against the limit). A top-tier venue with weak fit ranks below a
strong venue with strong fit, and the report says why. "Out of reach" is a
legitimate verdict.

### D6. Two stores, mirroring the citation stores

`<construction>/requirements/venues.json` is canonical;
`venue-shortlist.md` is a generated mirror. Control-plane records under
`llm/`, never under `<paper>` and never under `docs/`, per ADR-0001. A mirror
without its JSON FAILs.

The shortlist survives an adoption. A desk reject in April should send the
author back to this file, not back to zero.

### D7. Harness portability: capability block in the role, dispatch in the skill

The role carries a capability table — `filesystem.read`, `filesystem.write`,
`shell.exec`, `web.fetch`, `web.search`, `scholarly.lookup`,
`human.request_decision` — naming what degrades without each. This is the first
agent in the package to carry the block designed in
`2026-10-01-harness-independence-audit.md`; it is a worked example of that
design rather than a retrofit of the other eleven.

The skill names the dispatch per harness: Claude Code Task subagent, OpenCode
subagent, read-the-role-inline for a harness with no subagents, and Step 1 only
for a harness with no network. The OpenCode installer needed no code change,
because it enumerates `agents/` and `skills/` generically — the architecture
from v1.10.0 held.

### D8. The check is optional by design

Most repos will never run `/research:find-venue`, because most repos are
written for a venue that was decided before the repo existed. So `venues`
PASSes with "no venue shortlist (optional)" when none exists, and no part of it
is a gate. What it does enforce, once a shortlist exists, is the evidence
discipline from D2 — because a shortlist that documents a standard and does not
check it is the failure mode this package has hit repeatedly.

## Registration points

A new agent or skill has to be named in six places. Recorded here so the next
one is mechanical:

1. `README.md` — the Skills table and the Agents table
2. `research/templates/CLAUDE.md.template` — the Agents and Skills tables that
   land in every scaffolded repo
3. `CHANGELOG.md`
4. `VERSION`, `research/.claude-plugin/plugin.json`,
   `.claude-plugin/marketplace.json` (the marketplace description counts the
   agents, so the count moves too)
5. `research/opencode/install.mjs` — only when the agent needs a scoped write
   permission; discovery is generic
6. `research/templates/scripts/RELEASED-HASHES.json` — regenerate whenever a
   plugin-owned script changes, or `upgrade.test.mjs` fails

## Not done

- **No venue data is vendored.** No bundled list of A\* conferences, no cached
  CORE table. It would be stale within a cycle and would read as authority.
- **`--adopt` does not switch the LaTeX template.** It records the template
  name; swapping the class file is `latex-agent`'s job and is a bigger change
  than a delta edit.
- **No submission.** The role does not create portal accounts, submit, or
  register for anything.
- **The capability layer is still per-role.** D7 adds the block to one agent.
  Making the harness adapters read it is the unimplemented part of the
  2026-10-01 audit and is unchanged by this release.
