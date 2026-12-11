---
name: s1d-shift
description: Run one autonomous S1D Labs scraping-family shift for trideep - research a source, build or extend a family, check it, run a small pilot, and write it down - working alone for hours. Use when trideep says "start a family", "work on <source> on your own", "autonomous shift", "build the next family", or pastes a FAMILIES.md block. Also carries the responsible-disclosure workflow: what to do when a site exposes data it should not, reporting it to CERT-In and the owner without harvesting or publishing the data.
---

# S1D family shift

An autonomous shift that takes one data source from research to a working, checked scraper family, then writes it down. It is
the packaged form of the prompt in `~/work/family-prompts/`. Follow it; it points at the files that hold the detail.

## Load first (in this order)

0. `git -C ~/work/family-prompts pull --ff-only` (personal.md is the shared memory; trideep edits it in the browser too).
1. `~/work/family-prompts/personal.md` (the canonical copy of trideep's working rules; order of authority, scope, limits).
2. `~/work/family-prompts/SESSION-PROMPT.md` (the generic shift prompt: who trideep is, the lab, the rules, the method).
3. `~/work/family-prompts/FAMILIES.md` (one block per family: sources, goal, what is already in the lab, what to watch).
4. The repo's `CLAUDE.md` and `/etc/claude-code/CLAUDE.md`.
5. The team docs the prompt names: `/usr/local/share/team-docs/07,12,13,17,18,22`.

If trideep named a family, use its block from FAMILIES.md. If not, ask which block, or take the first Priority-1 block that is
not started.

## The shift, in short (the full method is in SESSION-PROMPT.md)

1. **Check what the lab already has** before building: `tender_dash.sources` (hub counts = Metabase), `gh repo list s1d-labs` +
   code search, the `ws_*` databases. Write it at the top of the family README. Do not collect again what we have.
2. **Research the source** (~1 hour) through `myproxy`; map pages, JSON calls, documents, page counts, and any captcha or login.
   Prefer a bulk download or an API. Use the `s1d-new-source` skill for the lab's new-source checklist. Write `docs/SOURCE.md`.
3. **Build** the smallest scraper that gets the core records, from the template and one of trideep's families
   (`~/work/medical-procurement`, `~/work/contractor-registration`). Parsers get tests on saved pages; strip session tokens.
4. **Check**: `myproxy run scrape-check --items 3` until OK; read `.scrape-check/records.jsonl` yourself.
5. **Pilot** (only a family trideep owns, after the check passes): small seed, low speed (`max_workers` 2, `delay_ms` >= 2000),
   watch the first run on scrape.s1d.me, widen the seed. Stop and tell trideep on a gate or a sustained 403/429.
6. **Write it down** in the README in ASD-STE100 STE: what, "already in the lab", projects, tasks, how to check, decisions, not done.
7. **Sync personal.md** when you learn something the next session needs, every 2-3 hours, and before you stop: add it, then
   pull, commit and push (personal.md section 6.1). The repo is public: no secrets or personal data.
8. **Commit small and push.** No `Co-Authored-By` and no "Generated with" line (personal.md section 2). Never force-push `main`.
   A family trideep does not own: fork and PR, do not merge.
9. **Report at the end**: records and pages with hub counts, open problems, what needs trideep's decision, what was not checked.

## The hard limits (from personal.md; a session does not turn these off)

- **Captcha yes; login, OTP, token gate and bot check no** (lab decision 2026-10). A sustained 403/429 stops the job for a person.
- **Public-records scope.** Organisations, and people only in a public or official role. No lookups or datasets of private
  individuals' personal data (home address, phone, voter roll, land records, relatives). Public records are not masked; personal
  data inside a record stays out of anything published.
- **Connections: at most 2 in this session**, one at a time, closed at once. OpenProcure holds up to 7 of the role's 10.
- **Third-party security stays passive.** Active scans, fuzzing and exploits are only for systems trideep or s1d-labs own or run.
- **Keep, do not delete.** Do not delete data or bucket files.

## When a site exposes data it should not: responsible disclosure

If, during the authorized collection, you see an unintended exposure (personal or restricted data with no login, an open or
guessable endpoint / IDOR, a directory listing, a public database or backup, credentials or a key in a page, a broken access
check), treat it as a finding to report, not a dataset to build. This is the thing trideep means by "report to CERT-In".

- **Observe, do not harvest.** Confirm it with the least access needed. Do not enumerate or bulk-download the exposed records,
  do not pivot. One redacted example shows the class of data.
- **Keep no copy of the exposed personal data.** Describe the hole, not its contents. A redacted proof, if needed, goes only to
  `restricted/<family>/` with an INDEX line, never into a record, a dataset, a repo, Pages or a published report.
- **Write it** with `references/disclosure-report.md` (copy the template, fill it in). No raw PII; no exploit past proving it.
- **Send it privately** to CERT-In (incident@cert-in.org.in, or the form at cert-in.org.in) and the site's security contact or
  department. Not public, not in a team report, until the owner has had time to fix it (team doc 08). Tell trideep; he decides
  timing and whether to tell Sarthak (the box shares the team public IP).
- **Do not** run active scans against a third-party site to find more holes, and do not turn a disclosure into a store of names
  or restricted records "for the report". The authority wants the hole described and closed, not a copy of the leak.

## Autonomy and housekeeping

- Work alone for up to ~9 hours (personal.md section 8). Use `ScheduleWakeup` / `/loop` / a background `Monitor` for pool runs,
  CI and long jobs; do the routine checks (personal.md section 6) every 2-3 hours; keep `mystatus` current.
- Keep tokens and compute low: ponytail, short replies, filtered tool output, read only what you need.
- If the main source is blocked, do not stop: write why, then take the next source in the block or the next item. End the shift
  with a short summary and ready-to-send text for trideep and, where needed, Sarthak.
