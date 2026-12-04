---
name: find-venue
description: Find and rank candidate venues for this paper or proposal - conferences, journals, workshops, funding calls - top tier first, with every tier read off a named ranking and every deadline off the venue's own call. Writes a shortlist; --adopt records the choice in the delta. Advisory - it never picks for you.
argument-hint: "[--kind conference|journal|workshop|funding-call]... [--year 2027] [--refresh] [--adopt <venue-id>]"
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, WebFetch, Task
---

# research:find-venue

Answers **"where should this go, and is it in reach?"** It ranks top tier
first, because that is the question authors actually ask, but it reports fit and
feasibility beside the tier so a flagship that would bounce the paper does not
outrank a strong venue that wants it.

This is upstream of `/research:peer-review`. `venue-reviewer` reviews the paper
against the venue **already named in the delta**; this skill helps choose that
venue. Running it does not change the delta until you pass `--adopt`.

## Path resolution

Read `docs/research-delta.md`. If it does not exist, stop and tell the user to
run `/research:establish`. If a governance delta exists, it is authoritative for
the memory-bank and roadmap paths. Look for
`llm/governance/governance-delta.md` first, then the legacy
`docs/governance-delta.md`.

Resolve every placeholder from the research delta:

| Placeholder | Delta field |
|---|---|
| `<construction>` | Construction Path |
| `<paper>` | Paper Path |
| `<bib>` | Bibliography |
| `<memory-bank>` | Memory Bank |

The shortlist is a control-plane record. It lives under
`<construction>/requirements/`, never under `<paper>` or `docs/`.

## Arguments

```
/research:find-venue [--kind conference|journal|workshop|funding-call]...
                     [--year <yyyy>] [--refresh] [--adopt <venue-id>]
```

- `--kind` may be repeated. The default is all kinds for a paper, and
  `funding-call` only when the delta's Paper Type is `proposal`.
- `--year` is the target submission year. The default is the current year, or
  the next one if it is already past October.
- `--refresh` re-verifies the tiers and deadlines of an existing shortlist
  instead of building a new candidate set. Use it when a shortlist has gone
  stale; deadlines move every cycle.
- `--adopt <venue-id>` writes the chosen candidate into the delta's `## Venue`
  table. It does nothing else, and it is the only mode that edits the delta.

## Harness portability

The work is done by the `venue-scout` role, which declares the capabilities it
needs (`filesystem.read`, `filesystem.write`, `shell.exec`, `web.fetch`,
`web.search`, `scholarly.lookup`). Dispatch depends on the harness:

- **Claude Code** — launch `venue-scout` as a subagent with the Task tool, so
  the scouting runs in a fresh context and does not crowd this session.
- **OpenCode** — the installer generates `research-venue-scout` as a subagent;
  invoke it the same way.
- **A harness with no subagents** — read
  `agents/venue-scout.md` from the plugin root and follow it inline. The role
  is written to work either way; nothing in it depends on being a subagent.
- **A harness with no web access** — run Step 1 only (the local bibliography
  tally), write the stores with every `tier` as `unverified`, and say plainly
  in **Could not verify** that no network was available. A shortlist with
  honest gaps is useful; a shortlist with invented rankings is not.

## Procedure

1. **Resolve paths and arguments.** Read the delta, confirm the construction
   path, parse the kinds, year and mode. Stop if there is no delta.

2. **Read the research.** The delta's `## The Research` section drives every
   fit verdict. If About, Core claim and Audience say "not captured", warn that
   the fit scores will be weak and suggest filling them in first — but
   continue, do not block.

3. **Check for an existing shortlist.** If
   `<construction>/requirements/venues.json` exists and `--refresh` was not
   passed, show its date and candidate count and ask whether to refresh or
   rebuild rather than overwriting it silently. In an unattended run, refresh.

4. **Dispatch `venue-scout`.** One run, per the harness rules above. The role
   owns discovery, tier evidence, deadlines, fit, feasibility and both output
   files. Do not do its work here and do not pass it your own opinion of which
   venue is right.

5. **Verify the record mechanically.** After it returns, run the checker and
   read the `venues` check:

   ```bash
   node <paper>/scripts/research-checks.mjs --json
   ```

   It validates the schema, that every ranked candidate carries tier evidence
   with a retrieval date, and whether any listed deadline has already passed.
   If the check FAILs, say so and do not present the shortlist as sound.

6. **Report.** Print the candidate table — top tier first — and the
   **Recommendation**, **Could not verify** and **Needs the author** sections.
   Name the file paths. Then stop: the author chooses.

## Adopting a choice

`--adopt <venue-id>` takes one id from `venues.json` and writes the delta's
`## Venue` table from that record:

| Delta field | From the record |
|---|---|
| Venue | `name` plus `acronym` and `track` |
| Template | `template` |
| Page Limit | `page_limit` |
| Page Limit Counts | `page_limit_counts` |
| Submission Deadline | `deadline.full_paper` |
| Submission Portal | `call_url` |
| Anonymised | `anonymous` |

Rules for this mode:

- Refuse an id that is not in `venues.json`. Do not accept a venue name typed
  on the command line — adopting means adopting something that was evidenced.
- Refuse a record whose `deadline.cycle` is `previous` unless the author
  confirms, and say that the dates are last cycle's.
- Leave `Template files` alone if the real class file has not arrived; the
  established convention is `article (PLACEHOLDER — awaiting <venue> class
  file)`, which `/research:audit` reports every run.
- Show the before-and-after of the Venue table, then write it.
- Say what changing the venue now implies: a new page limit that the paper may
  exceed, a template switch, and anonymity. Run
  `node <paper>/scripts/research-checks.mjs` afterwards and report the
  `anonymity`, `page-limit` and `template` results, because an adoption is the
  single most common way those three start failing.
- Append one line to `<memory-bank>/activeContext.md` recording the choice and
  the deadline, or tell the user to run `memory-agent` if the memory bank is
  governed by a governance delta that routes writes elsewhere.

Adopting does not delete the shortlist. Keeping the rejected candidates is the
point: a desk reject in April sends you back to this file, not back to zero.

## What this skill will not do

- It will not choose the venue. Ranking is evidence; the decision is the
  author's.
- It will not submit anything, create an account on a submission portal, or
  register for a conference.
- It will not add references. If scouting turns up work that should be cited,
  it is reported under **Needs the author** and `citation-agent` verifies and
  adds it.
- It will not rank from memory. A tier with no source is `unverified`, and a
  deadline that no call page confirmed is not written as a date.
