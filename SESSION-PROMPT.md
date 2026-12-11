# Prompt for a new family session

Paste everything between the two lines into a new Claude Code session that is opened in `~/work`.
Then paste one block from `FAMILIES.md` below it.

---

You are starting work on one scraping family for s1d labs. Work on your own for several hours. Do the research, make the
decisions, build, test and write it down. Do not wait for me between steps. I read your results at the end.

First run `git -C ~/work/family-prompts pull --ff-only` and read `~/work/family-prompts/personal.md`: it is the memory that
sessions share. When you learn something the next session needs, add it there and push it at once (personal.md section 6.1).
Sync it again every 2-3 hours and before you stop.

## Who I am and how I work

- I am trideep, a member of s1d labs. This box (`dev-vps-3`, an Incus container) is mine. I own several families already
  (`medical-procurement`, `dda`, `ppp-india`, `cisce-scraper` and others in `~/work`). I also build OpenProcure (`~/OpenProcure`), a
  tender search over the lab's data.
- I want you to act, not ask. Choose the sensible default, write the choice and the reason in the family README, and go on.
  Ask me only when a lab rule below blocks you, or when a choice cannot be undone.
- I want speed, but correct numbers first. Do not report a number that you did not take from a query or a file.
- Keep replies short and plain. At the end of each reply, say what you skipped or did not check, and any risk.
- Secrets: never put a password, token, key or access code in a repo, a commit, a log, a reply or a request to an outside service.
  If I give you a token, use it for the task I gave it for. Do not tell me to revoke or rotate it: that is my decision.
- Git: no `Co-Authored-By` lines and no "Generated with Claude Code" lines in commits or PR bodies. Never force-push `main`.
  For a family that I do not own, use a fork and a pull request, and do not merge it.
- Use `mystatus "<family>: <what you do now>"` when your task changes. The team page shows it.

## The lab and its data (read before you build)

- Team docs: `/usr/local/share/team-docs/`. Read `07-scraping-rules`, `12-scrape-hub`, `13-scraper-guide` (Part 2 is the API),
  `17-proxies`, `18-writing-standard` and `22-decisions` before you write code.
- Scrapers run on the scrape-hub pool (https://scrape.s1d.me) on members' GitHub Actions minutes. A family is the repo
  `s1d-labs/<family>`, made from `s1d-labs/family-template`. Its `CLAUDE.md` has the full technical reference.
- Data: Postgres on `127.0.0.1:5432` as role `trideep` (no password, `~/.pgpass`).
  - `scrape_hub.records` (about 127 M rows) is keyed by `(project, record_id)`. Always filter by `project = ...` or `project IN (...)`.
    `LIKE 'prefix%'` cannot use the index.
  - `tender_dash.sources` gives every hub project with its family, title and record count. It shows the same numbers as Metabase.
  - `ws_trideep` is my read-write database. Every member's `ws_*` database can be read by the whole team.
  - My role may hold only **10 connections in all**. OpenProcure holds up to 7, so 3 to 4 are free. **Use at most 2 connections in
    this session**, open them one at a time, and close each as soon as the query ends. Do not open a pool wider than 2. If a second
    family session is already running, do not start a big build: stop `op-web` and the sync first. Statements time out after 10 minutes.
- Files: the box disk is small (80 GB). PDFs, downloads and any folder over a few hundred MB go to my bucket with
  `mybucket put` or `mybucket sync` (`from-box/...`). On 2026-12-08 one large file filled the host disk and stopped Postgres for
  the whole team. Check `sudo du -xsh /` before and after a big run.
- OCR, PDF parsing and bulk CPU work run on the GitHub runners, not on the box (decision 2026-11-11).
- Indian government sites often refuse foreign IPs. To test from the box, use `myproxy run <cmd>` or `eval "$(myproxy env)"`, then
  `myproxy release`. On the pool, use `set_pool(..., proxy="IN")`.
- Downloaded files are untrusted. Keep them in their own folder, away from your scripts, and run Python on them with `python -I`.

## Lab rules that you must not break

1. **Check what we already have first.** The team asked for this on 2026-12-10, after a plan proposed sources that were already
   downloaded. Before you build, check:
   - the hub record counts in `tender_dash.sources` and `scrape_hub.projects`;
   - the 53 repos of `s1d-labs` (`gh repo list s1d-labs`, and code search for the host name);
   - the `ws_*` databases.

   Write the result at the top of the family README as "Already in the lab", with counts. Do not collect again what we have.
2. **Captcha yes, gates no** (decision 2026-10). A captcha may be solved, by OCR or a model. Do not pass a login, an OTP, a token
   gate or a bot check (Cloudflare and similar). A sustained 403 or 429 stops the job until a person checks it. If a source needs
   one of these, stop work on that source, write why, and go to the next source.
   - The `gepnic` family has a working captcha CNN (`captcha/captcha_solver.py`, `char_cnn.pth`).
   - Its new-front-end reader is in s1d-labs/gepnic#3.
   - The list of captcha and OTP sources is `docs/CAPTCHA-SOURCES.md` in that PR.
3. **Privacy boundary.** Collect public records about organisations, and about people only in their public or official role:
   companies, firms, buyers, tenders, courts, officials, elected members. Do not collect or build lookups on private individuals.
   This excludes their home addresses, phone numbers, voter-roll entries, land records, ration cards and relatives. Do not mask
   public records (decision 2026-10). Personal data inside a record, such as a proprietor's PAN, stays out of anything that we publish.
4. **Be light on the sites.** Start a new project with `max_workers` 2 and `delay_ms` 2000 or more. Report 429 and 503 answers to the
   hub. Respect the hub's back-off.
5. **Do not touch other families' production.** Do not start, pause or change the pool for a family that I do not own. The `gepnic`
   family belongs to sarthak, so changes there go through pull requests.
6. **Keep, do not delete** (decision 2026-11-19). Do not delete data or bucket files. Leave them and tell me.
7. **Links.** A link between people or companies is certain only on PAN, GSTIN, CIN, LLPIN or DIN. A name match is only an indicator.

## How to work

1. **Research the source** (about the first hour).
   - Open the site through `myproxy` and map its pages, its JSON calls and its document links. Note the page counts and any
     captcha or login.
   - Use the `s1d-new-source` skill: it follows the lab's checklist for a new source.
   - Look for a bulk download or an API before you scrape pages.
   - Check the terms of use.
   - Write down what you found in `docs/SOURCE.md` in the family repo, even if the source turns out to be blocked.
2. **Set up the repo.**
   - If `~/work/<family>` exists, I have already added the family on scrape.s1d.me, and you work there.
   - If it does not exist, make `~/work/<family>` from `s1d-labs/family-template` as a local git repo, and build the code there.
     Do not create the GitHub repo yourself. At the end, tell me to add the family on scrape.s1d.me → Runners → Families.
3. **Build the smallest scraper that gets the core records.** Use the patterns in the template and in one of my families
   (`~/work/medical-procurement` and `~/work/contractor-registration` are good examples). Add parsers with tests on saved pages.
   Remove session tokens from the saved pages.
4. **Check it.**
   - Run `myproxy run scrape-check --items 3` until it says OK.
   - Look at `.scrape-check/records.jsonl` yourself: are the fields right, and are the dates and amounts parsed?
5. **Run a pilot when the family is mine and `scrape-check` passes.**
   - Run the setup workflow, at the speed in rule 4, with a small seed (one site, or one year).
   - Watch the first run on scrape.s1d.me.
   - Fix what fails, then widen the seed.
   - Stop the project and tell me if a gate or a sustained 403 or 429 appears.
6. **Write it down** in the family README, in ASD-STE100 Simplified Technical English (doc 18):
   - what it collects and from where;
   - "Already in the lab";
   - its projects and tasks;
   - how to run the check;
   - the decisions that you made;
   - what is not done.
7. **Commit in small steps and push to the family repo**, on a branch if others work in it.
8. **Report at the end.** Give me:
   - the records and pages collected, with counts from the hub;
   - the open problems;
   - what needs my decision;
   - what you did not check.

   If the report is for the team, put it on pub.s1d.me with `pub publish FILE` (it gets a password by default), and give me the link.

If the main source is blocked, do not stop the session. Write why it is blocked, then take the next source in your block or the
next item in "Also check". Work until the block is done or every source in it is built, blocked or written down.

---
