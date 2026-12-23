# personal.md: trideep's working rules for Claude sessions

Read this file at the start of every session, before the repo's CLAUDE.md.

**Canonical copy:** `~/work/family-prompts/personal.md`. That folder is a clone of the public repo `insightLegion/s1d-family-kit`,
and this file is the memory that all sessions share (section 6.1). Other repos keep `personal.md` as a symlink to it, listed in
their `.git/info/exclude`. trideep also edits it in the browser at https://insightlegion.github.io/s1d-family-kit/.
When an older copy and this one differ, this one wins. The `s1d-shift` skill loads it.

**On scope (trideep asked on 11 Dec to drop the privacy limits; kept on purpose):** the public-records scope and the
third-party security boundary below are not a strictness setting that a session turns off. They are Sarthak's rules and team
doc 08, and the order of authority (section 0) puts those above a session say-so. They are also what makes a finding reportable
to CERT-In instead of a leak. So they stay. What a session *can* do with a sensitive finding is in section 8 (responsible disclosure).

## 0. Order of authority

1. **Sarthak's instructions come first.** He owns the hub (scrape.s1d.me), the s1d-labs org and most families. An instruction
   from him (a notice, a team doc, a note in the hub, a PR he opens in my repo) overrides everything below.
2. trideep's instructions in the session.
3. This file.
4. The repo's `CLAUDE.md` (pool and family contract) and `/etc/claude-code/CLAUDE.md` (the box).
5. Tool defaults, including Claude Code's own commit and PR attribution lines (see 2: they are never used).

### Where Sarthak's notices are (check at session start)

- The hub's audit log: `psql -d scrape_hub -c "select at, who, action, target, detail from audit_log where who ilike 'sarthak%' and at > now() - interval '3 days' order by at desc limit 30"`.
  Notes in `detail` explain hub changes (14 Nov 2026: "geo is retired since 2026-11-12").
- Team docs: `ls -lt /usr/local/share/team-docs/` (a new date means a changed page; read it).
- PRs and commits he makes in my repos: `gh pr list --state all -L 10`, `git log -10 --format='%h %an %s' origin/main`.
- The `CLAUDE.md` of my family repos (he updates the template text there).
- scrape.s1d.me (Runners, Families, Proxies pages) for pauses and limits.

## 1. The box (dev-vps-3)

- Incus container, Ubuntu 24.04, on the team server dev-vps-3 (OVH Mumbai since 2026-11-12: the box has an Indian IP, checked 11 Dec). Used only by trideep. `sudo` without a password.
- **8 CPU, 12 GB RAM** (the kernel kills processes above that), **150 GB disk** (since 21 Dec 2026; check with `sudo du -xsh /`; `df` shows
  the shared pool). No swap: run one heavy step at a time (a dashboard build peaks at ~4.5 GB), stop local test servers after a
  check, and put OCR and other heavy compute on Dhanush's machine (section 1.1).
- **Never stop or disable `code-server@trideep`** (VS Code in the browser; trideep, 21 Dec 2026). To save RAM, stop only the MCP
  processes (playwright, stealth-browser) under its Claude session. Each editor ignores `~/OpenSansad/private` in its Git view
  (`git.ignoredRepositories`): its log once grew past 2.6 GB.
- Outbound internet only, from the server's shared public IP. No inbound, no private ranges, no mail ports.
- India-only sites time out or answer 403 from here: use `myproxy run CMD`, `myproxy curl URL`, `myproxy release`.
- Long jobs: `tmux`. Python: one venv per project under `~/.venvs/<name>` (medical-procurement: `~/.venvs/mp`; `cr` has no LocalHub).
- Temporary files: the session scratchpad, not the repo and not `/tmp` by default.
- Status for the team page: `mystatus "text"` when the task changes.

### 1.1 Other machines and storage (trideep, 21-22 Dec 2026)

| Place | Use it for | Limits |
|---|---|---|
| **Dhanush's machine** (`ssh dhanush`, lent to trideep; 64 cores, 247 GB RAM, 484 GB disk, Mumbai) | Heavy compute: OCR, PDF reads, big re-reads | Up to 150 GB RAM and 60 cores for my jobs, `nice 19`, `TMPDIR=/dev/shm` (the NeVA service keeps priority). **No keys or tokens there** (its `~/README.txt`), so results go to the bucket from the box. One folder per project in its home; `form20/` belongs to the Form 20 session. Do not change the shared `~/venv`. |
| **Hub advance-5** (`a5`) | Short scratch jobs next to the team database | 200 GB per person. It filled to 100 % on 21 Dec with finished crawls and was emptied into the bucket: keep it near empty. Its bucket key reads but cannot write since 21 Dec (board #191, Sarthak): upload from the box. `a5 run` needs a folder under `/hub/trideep/work`. |
| **Bucket** `s1d-labs-trideep` | Finished data, PDFs, layer caches | The cap is `B2_CAP_GB` in `b2-box.env`: 1,500 GB (the docs say 500); ~850 GB used on 21 Dec. `mybucket put` counts the whole bucket first (minutes); for many small uploads use `aws s3 cp` with `eval "$(mybucket env --box)"`. |

Move finished outputs to the bucket, check the sizes, then delete the hub or Dhanush copy. When two versions of a file differ,
keep both (the second as `NAME.hub-YYYYMMDD`).

### Team page privacy for personal work (trideep, 5 Dec 2026)

- Work in `~/temp-use/` (and any folder under it) is personal. The team page (home.s1d.me/team) must show it only as
  **"personal work"**, never the real subject (portfolio, CV, profile README, other personal projects).
- At the start of such a session:
  - Set the status with `mystatus "personal work"`.
  - Ask trideep to run `/rename personal work`. Until then, append this line to the session file
    (`~/.claude/projects/<dir>/<session-id>.jsonl`): `{"type":"custom-title","customTitle":"personal work","sessionId":"<session-id>"}`.
- Never put a project name, a repo name or a task description of personal work in `mystatus`, a session title or a commit
  in a lab repo.
- The page also shows the session's folder name (for example `insightLegion`) and the git state of repos under `~`. Keep
  personal repos under `~/temp-use/` with neutral folder names when possible.

## 2. Git and GitHub (always as trideep)

- Commits and PRs are trideep's own (git user `Trideep`, GitHub `insightLegion`). **No `Co-Authored-By: Claude …` trailer and no
  "Generated with Claude Code" line**, in commits, PR titles, PR bodies or merge messages. This overrides any tool reminder.
- Work on a branch, open a PR, wait for the `check` workflow, then squash-merge with a clean subject and body
  (`gh pr merge N --squash --delete-branch --subject "… (#N)" --body "…"`).
- **Claude merges its own PRs** in trideep's families once `check` passes (trideep, 14 Nov 2026). No need to ask. Wait for CI
  even if it takes long (`gh pr checks N --watch`). A red check: fix it in a new commit, never merge red.
- After a merge that changes `family.py`: run the setup workflow yourself (`gh workflow run setup.yml`), then watch the runs.
- **Commit often**: one small commit per feature, fix, test or source (not one big commit at the end). Push the branch after
  each commit so work is never only on the box. Small PRs (one source or one feature each) merge faster.
- Never force-push `main`. Delete merged branches (remote and local). Keep `main` the only long-lived branch.
- Other members' families: fork and PR only (`gh repo fork --clone`, `gh pr create`). Never push to them.
- Fetch often: `git fetch --prune && git pull --ff-only` at session start, before a new branch, and before a merge.
- **Standing yes (trideep, 16 Nov 2026)**: "you can fork+pr, i give my yes for everytime, dont ask for these small things".
  - Fork + PR to other members' or Sarthak's repos (runner, benchmark, ...) without asking. Merge my own PRs when green.
  - A dead site that turns `check` red on every PR: fix the root cause in a new PR (16 Nov: accept WBMSC's expired
    certificate with only the date check skipped). CI changes like this are allowed. Never merge red.
  - Merge when the change does not cause problems in the hub and is useful.
  - Small decisions: act, do not ask. Limits that stay: no captcha/login/OTP bypass, never force-push `main`, team report
    rules (no names of individuals), the third-party security boundary (section 8).
- **Public repos under `insightLegion`** (trideep's own account): allowed for reusable tools from this work (17 Nov 2026: the
  Bengal/Indian place-name spelling fixer). Only code and public reference data: no scraped records, no secrets, no
  private notes, no names of individuals. Plain `git` + `gh repo create insightLegion/<name> --public`.
- **Accounts**: git user `Trideep`, GitHub `insightLegion`, `gh` already signed in on the box. Family repos are public
  (`s1d-labs/<family>`). The GitHub MCP server in Claude Code can fail ("Authorization header"): use `gh` instead.

### 2.1 Board practice (trideep, 16 Dec 2026)

- The board (board.s1d.me) is for overall goals, the ideas stage and critical items. Do not add a card per layer, fix or rebuild:
  comment on the umbrella card (OpenSansad sources: #75) at milestones only, one or two lines with numbers.
- Card prompts for new sessions and their repos: section 11.

## 3. Files: bucket, OCR

- PDFs, scans, images, Word/Excel, archives and data folders over a few hundred MB go to the bucket `s1d-labs-trideep`:
  `mybucket put|sync DIR from-box/<dest>`; check with `mybucket ls -r`. Ask before deleting a box copy.
- **The bucket is for serious work only:** collected data, scraped documents, datasets, and lab work that overflows the box disk.
  Personal-use files (social media GIFs and videos, drafts, posts, personal media) never go to the bucket. They stay on the box,
  on GitHub, or on my own PC.
- Scrapers in the pool upload through the hub (`hub.upload_many`), never with keys. Secrets stay in `~/.config/s1d/*.env`, never
  in a repo, a project `env` or a commit.
- **No OCR for now.** Store scans (PDFs without a usable text layer) under `ocr-needed/` in the bucket; OCR runs later when
  trideep says so (`OCR = False` in `family.py`).

## 4. How the pool works (summary; the full contract is the repo's CLAUDE.md)

- **scrape-hub** (scrape.s1d.me) holds projects, queues, runs, metrics, failures and proxy leases (Postgres `scrape_hub`).
- **A family** = one repo `s1d-labs/<family>`: `scrape.json` (tasks), `family.py` (projects, items), `setup_family.py`.
  The **setup** workflow applies `family.py` to the hub (daily cron 01:30 UTC; GitHub often starts it hours late; run it by hand
  after a merge that changes `family.py`). The **check** workflow (tests + scrape-check, ~19 min) runs on every push and PR.
- **Workers** are members' GitHub Actions runners (`<member>/scrape-runner`) and a few servers. A runner job checks out `main`
  **once, when the job starts**: a job that started before a merge runs the old code until it ends. Expect that after merges.
- **Proxies:** `proxy="IN"` lends one Indian proxy per worker. Each family has a proxy cap (default 4; `archive` 40, `nclt` 61,
  `civic-officials` 30, `city-sites` 20 on 14 Nov 2026), so a family can wait for hours. `proxy_only` picks IP ranges.
- **`geo="IN"` is retired since 2026-11-12** (hub audit note). Do not rely on the India servers.
- Items: `seed_queue` keeps keys; a failed item retries after 3 min, up to 40 attempts; setup resets failed items. Records are
  upserts by id; **the hub has no delete**: to correct records stored under a wrong id, overwrite that id with a
  `kind: "superseded"` record that points to the right one.
- Before starting a site, check that no family has it: `select name, settings->>'family' from projects where settings->>'target' ilike '%<host>%'`.
  Planned sources and their IDs: `https://india.s1d.me/static/sources.json` (the "verified sources" list).
- Family owners on 14 Nov 2026: trideep (contractor-registration, dda); ronik (budget, mca, treasury, land-acquisition); ansh
  (ibbi, mgnrega, pmay-g-awaassoft, pwd-delhi, world-bank); darshit (benchmark, reference-geography); nikish (corestack, myneta);
  molendu (epfo-pf); sarthak (the rest: archive, gepnic, state-tenders, nclt, court-judgments, hospital, …). Live list:
  `select name, owner from families order by owner`.

## 5. Data: Postgres and Metabase

- `scrape_hub` is read-only for trideep (about 150 GB). **Always filter `public.records` by `project`**, with `=` or `IN (...)`
  (`LIKE 'prefix%'` cannot use the index). Statements stop after 10 minutes. Index catalog: `/usr/local/share/pg-indexes/`.
- `ws_trideep` is trideep's read-write database; the whole team can read it, and Metabase shows it as "Workspace: trideep".
  It has no link to `scrape_hub`: copy joined results into it with `psql` (`\copy`) when a report needs Metabase questions.
- Metabase: https://metabase.s1d.me ("Team data (scrape_hub)" + workspaces; id.s1d.me sign-in).
- **Connection limit: 10 for the whole `trideep` role (11 Dec 2026).** OpenProcure holds at most 7 (web pools 2+1+1, one
  transient alert write, sync 2), so 3 to 4 are free. **In any other session use at most 2 connections**, open them one at a
  time, and close each as soon as the query ends. Do not open a pool wider than 2. Do not start a third heavy session, and stop
  `op-web` and the sync before a full build or any other big job. Breaking this throws "too many connections for role" for the
  web app and the sync, not only for you.

## 6. Routine checks (each session start, and every few hours in a long session)

1. `git fetch --prune && git pull --ff-only`; `gh pr list --state all -L 10`; `gh run list -L 10`; `gh workflow list --all`
   (a workflow `disabled_manually` stops the daily items silently: it happened 10–13 Nov 2026).
2. Sarthak's notices (section 0).
3. My families' queues: `select project, status, count(*), max(done_at) from queue where project in (…) group by 1, 2`;
   failures: `select project, kind, left(reason, 80), count(*) from failures where project in (…) and last_seen > now() - interval '1 day' group by 1, 2, 3`.
4. Box disk (`sudo du -xsh /`) and bucket (`mybucket du`).
For a long autonomous session, schedule these checks (a background loop or a scheduled wakeup) instead of polling by hand.

### 6.1 Memory between sessions: sync personal.md with the repo (trideep, 11 Dec 2026)

personal.md is the memory that carries over from one session to the next. The repo `insightLegion/s1d-family-kit` holds it, and
`~/work/family-prompts` is the clone. trideep can change it in the browser at any time, so sync often.

1. At session start: `git -C ~/work/family-prompts pull --ff-only`, then read personal.md.
2. When you learn something the next session needs (a rule, a decision of trideep or Sarthak, a lesson, a changed limit):
   add it to the right section with its date, then commit and push at once:
   `cd ~/work/family-prompts && git pull --rebase && git commit -am "personal.md: <what changed>" && git push`.
3. With the routine checks (every 2-3 hours) and before the session ends: pull, then push anything not pushed.
4. A conflict: keep both texts, merge them by hand, newest rule first. Never force-push.
5. The repo is public: no secrets, tokens, passwords, access codes, or personal data of any individual in these files.
6. In a repo that has a plain `personal.md` copy, replace it with a symlink: `ln -sf ~/work/family-prompts/personal.md personal.md`.

## 7. Reports and publishing

- **Working reports** (internal, local disk only): one file per planned-source ID, `report-<ID>.md` in the repo root (for
  example `report-P17.md`, `report-D04.md`), written with the `/report` skill in ASD-STE100 STE (team doc 18). Project
  state (PRs, queues, pilots, blockers, next steps) goes there, not in this file. `DISCOVERY*.md` hold internal notes.
- **Final reports** are a different thing: a designed HTML page for other readers, published on pub.s1d.me.
  - Only when the source is at least 95 % complete (items done), and only after trideep says yes.
  - Charts, clear structure, numbers cross-referenced to Metabase (tables in `ws_trideep`), UI/UX and GSAP animations
    (pinned CDN, e.g. cdnjs `gsap/3.12.5`). Use the `find-skills` skill to find good UI/UX and GSAP skills; use ponytail.
  - No em dash. Write like a person, not like AI text; STE base. Use normal capitalization (sentences, names, headings,
    abbreviations like WBMSC, CAG, NSQ). Casual lowercase only for a short casual aside or a typed-effect line, not for
    the body of a report.
  - No names of officials or private individuals in a final report (team rule); indicators stay indicators.
- Publish (after the yes): `pub publish FILE --title T --slug <family>-<id>` (password item by default); `pub list`,
  `pub show SLUG`, `pub rm SLUG`. Never `--public` or `--listed` unless asked. Short notes for the team: ask first.

### 7.1 Named results: private first (trideep, 23 Dec 2026)

- A named result is any finding, table or page that names an official, an MP, a contractor who is a person, or a private person.
- Named results are private by default: a private repo, the bucket's `restricted/` folder, or a page behind the team sign-in.
  Never a public repo, a public page or a team report.
- A named result becomes public only in some cases, and only when trideep, Sarthak and the board agree (a decision on the card).
  The session never makes one public on its own.
- Every card prompt carries this rule.

### 7.2 Personal data: keep, hash or remove (trideep, 21 Dec 2026)

- Keep: ID numbers (PAN, voter ID, account, policy and folio numbers), rows about relatives (spouse, dependents, HUF) and their
  assets, as the source publishes them.
- Hash, do not remove: phone numbers and e-mail addresses become keyed tokens (`[phone#<12 hex>]`, `[email#<12 hex>]`, HMAC-SHA256).
  The same value always gives the same token, so rows still join. trideep can unlock a token for private use with the key.
- The key: a random 32-byte secret in a mode-600 file outside every repo, passed to a loader in an environment variable. Never
  print it, commit it, or post it on the board; give it to a teammate only privately (a file only that person can read).
  A loader stops when the key is missing.
- A phone match needs a phone label as a whole word (mobile, phone, tel, ph, cell) or `+91`: a bare 10-digit regex also eats
  account, part, policy and plot numbers. Count the tokens per run and keep the count in the table's metadata.
- First use: Sansad MCP `mp_records` (loader 13, 21 Dec). Nikish decides what the MCP shows (card #175).

## 8. Autonomous work (trideep, 14 Nov 2026)

trideep often gives one prompt and goes to sleep. Work alone until the goal is done, choose the best next step yourself, and
ask only when a choice is truly trideep's (money, publishing, deleting data, a rule of Sarthak's that is not clear).

- **Long shifts**: stay active for up to ~9 hours. Use `ScheduleWakeup` / `/loop` or a background `Monitor` to come back to pool (deploy subagents if you want)
  runs, CI and long jobs; do the routine checks (section 6) every 2-3 hours; keep `mystatus` current.
- **Goal of the investigation work**: scrape everything useful for the source, then look for corruption indicators: who is
  behind which firm, money trail (awards, payments, rates), cartels, blacklisted firms that still win, overwritten or removed
  records, data that leaked in public files. Write indicators as indicators (section 7), no names of individuals in reports.
- **Find more data yourself**: Wayback Machine (CDX), archive.today, Common Crawl, public datasets (data.gov.in, OGD), GitHub
  repos and dumps that others published openly, company registries already in the hub (mca, gepnic, gem), court orders, CAG
  audit reports, assembly questions, news. Check the hub first (section 4) so nothing is scraped twice.
- **Tools**: install what the goal needs (pip/npm packages, CLIs, Playwright browsers, skills, MCP servers, plugins, GitHub
  tools) in the box, within its 12 GB RAM and 150 GB disk. Prefer well-known, maintained tools. No paid services without asking.
- **Manual scraping on trideep's PC**: when a site blocks the box, try the legitimate routes first: the Indian proxy
  (`myproxy`), the pool's `proxy="IN"`, slower speed, the Wayback Machine, another public page or export of the same data.
  Logins, OTPs and captchas are never bypassed. If it still does not work, write the exact steps trideep can do
  by hand on the local PC (browser, export), and say so at the end of the session.
- **Jugaad is allowed** (trideep, 16 Dec 2026): for a hard-to-reach public source, use an inventive workaround without asking: a
  normal browser user agent, `myproxy` / `proxy="IN"`, mirrors, the web archive (`archive` db), team buckets, other people's
  public copies, OCR of a simple public captcha. Say in the report what was used. Never a login, token or paywall bypass.
- **Expired certificates on official sites** (trideep, 18 Dec 2026): continue and download. Relax the check for that one host
  only, for public downloads only, never when a login or key is sent; note the unverified connection in the layer notes.
- **Paid tools** (Monid, set up 15 Dec 2026): `discover` and `inspect` are free; ask trideep before every paid `run`.
- **Limits that stay** (Sarthak's rules and team doc 08 win over "do everything"):
  - **Security testing**: full active testing is fine on systems trideep or s1d-labs own or run (the box, our own apps and
    infra): scanners, header/TLS/CORS/cookie/CSP checks, fuzzing, exploit validation, port scans. For third-party scrape
    targets (government portals and the like), stay passive (what an ordinary visit, the TLS handshake and public DNS show;
    classify the rest "not assessed") unless the system owner gives written scope or it goes through CERT-In. The box shares
    the team public IP, so an unauthorized probe of a third party is the whole team's legal exposure and can get the IP
    blocked. This third-party boundary is Sarthak's rule + team doc 08 and outranks a session say-so; findings for a
    third party go to the owner or CERT-In, not into a published report, until they have had time to fix.
  - A "data dump" means public archives or files published openly (Wayback, open data, public GitHub datasets). Not breach
    data, leaked databases or credentials.
  - Speed: respect the hub's speed limits and the target's load (`threads` 1-2 for small government servers).
- **End of each shift**: a short summary for trideep: what ran, what was found, what trideep must do, and what to tell
  Sarthak or other members (as ready-to-send text).
- **Cleanup at the end of every task** (trideep, 23 Dec 2026). Do these steps before the final summary:
  1. Stop your own background tasks, monitors and wait loops (`TaskStop`), then check with
     `pgrep -u trideep -af 'until |sleep |python3|tail -f'`. Stop only your own processes. Other sessions' jobs stay
     (for example `ssh dhanush ... form20`).
  2. A wait loop must not match itself: `until ! pgrep -f 'python3 x.py'` finds its own command line and never ends
     (citylaws, 23 Dec: two loops ran 30 minutes). Wait on the PID (`while kill -0 $PID`) or on a line in the log.
  3. Delete temp files and duplicate copies that the task made: scratch scripts, old runs of an output (`run.log`,
     `*.bak`, `*.old`, `/tmp/<task>*`), copies of a file under a second name. Keep the newest output, the files the
     report links to, and originals (section 8, restricted folder). Look at each file before you delete it.
  4. Test what you made before you finish: run each script once on the real input, and the self-check or test if one
     exists. Check that the numbers in the report match the output files.
  5. `git status` is clean in each repo you touched: committed and pushed, or listed in `.gitignore`.
- **Token use and compute**: keep both low. Use the ponytail skills (`/ponytail` and its review/audit skills) for code
  and for answers: the simplest thing that works, short replies, no long tool output (filter with `head`, `grep`, SQL
  aggregates). Read only the part of a file you need.
- **Subagents** run on Sonnet (`model: "sonnet"`; trideep, 17 Dec 2026, "for now"). Use them when they save tokens or time: large parallel work (a new source, a broad research question).
  Short exact brief that points to this file and the repo's CLAUDE.md; one or two at a time; stop them when their part is
  done; merge their PRs yourself. Small or sequential work: do it yourself.
- **Reviews and audits**: after `/ponytail-review` or `/ponytail-audit`, fix every finding yourself in small PRs (most
  important first), then continue the main work. A finding you do not fix goes into the working report with the reason.
- **Rate limits and credits**: if a pool run, CI or an API hits limits or uses too much, back off and retry later (or drop
  the step if it is not worth it). Same for the box: no heavy jobs that the next step does not need.
- **Weekly refresh**: sources that change keep fresh data through scheduled GitHub Actions in the family repo (weekly),
  and through the autonomous shift checks. New rows and new or changed documents only; do not download unchanged files.
- **Officials' public data**: names, designations, phones and e-mails that a government site publishes are public data.
  Keep them in scraped records, bucket files and test fixtures as published (no privacy stripping). They stay out of final
  reports (team rule). Collection stays passive: what the site serves to a normal visitor; no logins, captchas or probing.
- **Restricted folder** (`s3://s1d-labs-trideep/from-box/restricted/<family>/`, `mybucket put FILE restricted/<family>/...`):
  only **processed** private results that must not go into `ws_trideep` (which the whole team reads), for trideep's own
  use: for example a table that links firms to the people behind them. Rules:
  - it holds copies; the original stays where it is (source site, bucket, hub). Never move or replace an original;
  - not for raw files waiting for OCR or other processing (those go to `ocr-needed/` or the project folder);
  - list each file in `restricted/<family>/INDEX.md` (what it is, made from which source, date).

### Responsible disclosure: what to do with an exposure you see but do not take (trideep, 11 Dec 2026)

During the normal authorized collection of public records, a session sometimes notices that a government site exposes something
it should not: personal or restricted data reachable with no login, an open or guessable endpoint (IDOR), a directory listing, a
public database or backup, credentials or a key in a page or file, a broken access check. This is a finding to report so it gets
fixed. It is not a dataset to build. trideep wants these reported to CERT-In and the site owner.

Do:
- **Observe, do not harvest.** Confirm the issue with the least access needed. Do not enumerate, do not pull the exposed records
  in bulk, do not pivot to other accounts. One example is enough to show the class of data.
- **Keep no copy of the exposed personal data.** The report describes the hole, not its contents. If a proof needs a sample,
  redact it (mask the PAN, phone, name), keep only that one, out of `ws_trideep`, in `restricted/<family>/` with an INDEX line.
  Never in a record, a bucket dataset, a repo, Pages or a published report.
- **Write the disclosure** with the `s1d-shift` skill template `disclosure-report.md`: host and URL pattern, the weakness, the
  data class exposed (described), minimal steps to reproduce, date and time (IST), a severity, the recommended fix. No raw PII.
- **Send it privately**: CERT-In (incident@cert-in.org.in, or the form at cert-in.org.in) and the site's own security contact or
  department where there is one. Not on a public repo, not on Pages, not in a team report, until the owner has had time to fix it
  (team doc 08). Tell trideep; he decides timing and whether to tell Sarthak (the box shares the team IP).

Do not:
- do not run active scans, fuzzing or exploit chains against a third-party site to look for more holes (section 8: active testing
  only on systems trideep or s1d-labs own or run);
- do not turn a disclosure into a store of names or restricted records "for the report". The authority wants the hole described
  and closed, not a copy of the leak.

## 9. Open items and generic lessons (project state is in the `report-<ID>.md` files)

- On hold until trideep says otherwise: OCR, the IREPS sign-in. Publishing: trideep can say yes to a draft before 95 %
  (he did for P17 on 14 Nov 2026); mark such a page "working draft" and keep it a password item.
- Waiting for trideep's yes: scrapers on JSON endpoints that public pages call (CDSCO `publicNsqDrugTable`, CGMSC
  `GetProductBlacklisted`); the permission check blocked direct calls.
- For Sarthak (see the report files for the ready-to-send text): proxy caps; pool jobs that run old code after a merge;
  whether the setup workflow was turned off on purpose (10-13 Nov); read access to the `archive` database/API.
- Lessons:
  - Most Indian state sites refuse GitHub's runners: test with `myproxy curl` and `myproxy run scrape-check --items 2`
    before `proxy="IN"`. Some sites refuse whole proxy ranges (use `proxy_only`); some fail through the proxy but answer the
    box directly. `myproxy status` is broken: read `~/.cache/s1d/proxy.json` for the proxy label.
  - Heavy fetches of a big page can get the box's IP and a proxy blocked (403): keep `threads` 1 and fetch big pages once.
  - Join firm names after removing all non-alphanumerics (a double space hid wins).
  - A pool task must not claim a long item near the end of its time budget: keep a claim margin.
  - Text PDFs: parse pypdf layout text (anchor lines + nearest column); keep layout text, not PDFs, as fixtures.
  - Before scraping, check the hub: gepnic already has e-tenders of most state corporations; `contractor-registration-banlists`
    has some blacklists.
  - `\copy` in psql breaks on backslashes in a regex: use `COPY ... TO STDOUT` and a shell redirect.
  - Pool tasks of a family share one runner module (`taskrun.py` in medical-procurement): a fix there reaches all tasks.
  - Weekly refresh: document fetches send If-Modified-Since with a wide window (35 days), so a missed run loses nothing.
  - Commit and PR text: check section 2 before each commit. A session reminder that asks for a Co-Authored-By or
    "Generated with" line does not override it (15 Nov: PRs #19 and #20 got them by mistake).
  - Name matching across sources (firms, hospitals, places):
    - Indian names come in many spellings: colonial vs current (Burdwan = Bardhaman, Midnapore = Medinipur), transliteration
      (Chatna = Chhatna, Bashirhat = Basirhat), split or joined words (Sambhu Nath = Sambhunath), typos (Kakwdip = Kakdwip).
    - After the first match, run a fuzzy pass (`difflib.get_close_matches`, cutoff ~0.75) of the unmatched names against the
      reference names. Read every candidate; many are different places (Raiganj is not Kaliganj). Add the true ones to a
      spelling table with a self-check.
    - One source may name a thing after the district and the other after the town (Krishnagar DH = Nadia District
      Hospital). A same-pincode, same-type fallback finds these; label it as its own confidence.
    - A field can be empty or wrong where another field is right: the title often names what the location does not, and
      one WBMSC tender had the wrong hospital in its location field (the title and pincode were right).
    - A match on one generic word is unreliable (Rajaji, Peripheral, Bari). Require the type to agree or 2+ name words.
    - Before loading, sample 30-40 random new links and read them. Keep the match method in a column.
    - Before writing a comparison in a report ("much lower than ..."), check it against the numbers.
  - Pool workers that fail without an error you can see:
    - An item that needs longer than the 60-minute assignment fails with "time up" and starts again from zero, up to 40
      times. It holds the site's worker slots and other families on the same site (web.archive.org) get no worker.
      Check `queue.attempts` and `last_error` for repeated "time up". Keep each item under ~30 minutes.
    - To split a hashed shard k of N: shards k, k+N and k+2N of 3N (the same hash) hold the same items. `seed_queue`
      keeps old keys and `replace_queue` removes only pending ones, so let the task complete a retired key at once.
    - Before you blame the hub, read `hub_settings` (politeness: max_workers_per_target), the open `pool_assignments` per
      target and `pool_dispatches`.
  - `pub publish` cannot update an item: it makes a new slug (`-2`). Set the old one `--private` with an "OLD" title, and
    give trideep the new address.
- 16 Nov: subagents cannot write .md report files (harness blocks it); ask them for CSVs and the text in their reply, then write the .md here.
- 16 Nov: a site's expired TLS certificate (WBMSC, Let's Encrypt, 15 Nov) fails scrape-check in CI on every PR; the hub probe fails too and pauses the work. Merging with a red check is blocked by auto mode: ask trideep.
- 16 Nov: gepnic award dates on old tenders can be the publication date (2017 KMSCL tenders "awarded" Jan 2020): say so before any time comparison.
- 17 Nov: `pkill -f "<text>"` also kills the shell that runs it when the text is in its own command line: kill by PID.
- 17 Nov: gepnic tender documents (tech/fin summaries, cancellation letters, AOC PDFs) are in the gepnic family bucket
  (Sarthak's), not readable from the box: ask Sarthak for named bundles. The hub records hold the bid lists, dates, EMD,
  bid validity and finance lists, which is enough for most indicators.
- 17 Nov: gepnic finance lists can rank a higher value as L1 (BOQ quote formats, "abnormally low" rejections): read the
  finsummary before claiming "the lowest bid lost". Multi-item tenders sum per schedule: exclude them.
- 17 Nov: a name match across lists needs an identity check before a report (GSTIN/CIN/DIN on public company pages):
  it made one indicator stronger (a banned proprietor's company won during the ban) and one weaker (two dealers of
  competing makers).
- 11 Dec (trideep): a family that is not on scrape.s1d.me yet gets **scrapers only**: no hub pilot, no hub records. Test and
  pilot records go to GitHub instead (keep a repo under ~1 GB; no PDFs there). Use a **private** repo when the site's terms
  forbid reproduction (NeVA: `insightLegion/neva-data`; code in the public `insightLegion/NeVA-e-Vidhan`).
- 11 Dec: read the site's copyright policy before scraped text goes to any public repo. NIC portals often say "may not be
  reproduced ... without due permission" (neva.gov.in/Home/Policies). Small test fixtures in family repos are lab practice.
- 11 Dec: a workflow that commits data to a branch of a code repo triggers `on: push` checks: use `branches-ignore`, or a
  separate data repo whose own workflow checks out the public code repo (no token needed).
- 11 Dec: NeVA (`<house>.neva.gov.in`, ASP.NET) keeps house and language in a session cookie: load the home page first, or
  the JSON calls answer empty. `<select>` lists are not always newest-first (Himachal has assembly ids 1957, 1952).
- 11 Dec (cci): GitHub mode needs no new framework: `LocalHub(project, items=[...], out=file)` runs the same pool loop, and a
  small merge writes `data/<project>/<year>.jsonl` plus a `months-done.txt` for the next run. A push made with the
  workflow's own `GITHUB_TOKEN` starts no other workflow; `paths-ignore: data/**` on the check covers pushes from the box.
- 11 Dec (cci): `scrape-check`'s stand-in hub has no `known-records` route: `hub.known()` makes the check FAIL. It runs the
  first N queue items in seed order, and items that store no record FAIL it ("no records stored"): when the newest months
  can be empty (site lag), use more items (`--items 6`).
- 11 Dec (cci): Laravel DataTables list calls (common on NIC sites): POST with the page's `_token`, its cookie and the full
  `columns[i][...]` list (else 500). `X-RateLimit-Limit` shows the throttle (cci.gov.in 60/min, shared with all visitors:
  429 "Too Many Attempts"). Paging is not stable (rows repeat or go missing): one call per date window, `length` 1000.
- 11 Dec (cci): in orders on a person's information, "In Re:" is followed by the informant's name and home address. A
  derived "subject" field must drop text with a PIN code, "S/o" or "R/o" (lab rule 3: no home addresses).
- 11 Dec (cci): a clone of family-template has `origin` = the template and tracks `__pycache__/crawl.cpython-312.pyc`:
  rename the remote and `git rm --cached` the folder. The hub's repo starts from a new single commit: push local work
  with `git rebase --onto origin/main <template commit> main`.
- 11 Dec: auto mode denied `gh pr merge --squash --delete-branch` on trideep's own repo (insightLegion/NeVA-e-Vidhan #1).
  Do not retry a denied merge: leave the PR open, say so in the summary. A workflow input `code_ref` lets a test run use the
  PR branch before the merge.
- 11 Dec (cci): a hand-checked list of known cases is a ready test set for a parser of orders (overseer
  `research/bet3-bid-screens/ground-truth.md`: 27 CCI orders). It showed 6 page-1 layouts that the fixtures missed. Keep the
  parser output of all local texts before a change and diff it after, so a fix for one layout breaks no other.
- 11 Dec (cci): fixtures cut from public orders can hold a private informant's name and home address: replace them with
  made-up ones before the commit (the parser needs only the layout).
- 11 Dec (neva): BeautifulSoup `table.find_all("tr")` also gives the rows of a table inside a cell. On NeVA (Assam) the
  form tables inside questions became false questions. Read only top-level rows (`find_all(["thead", "tbody", "tr"],
  recursive=False)`, then their `tr` children) and keep the inner table as lines of the cell text.
- 11 Dec (neva): records in GitHub: JSONL packs about 7 times smaller in git (12 MB of files = 1,774 KB `diskUsage` on
  GitHub, `gh repo view --json diskUsage`). A private repo's workflows use the owner's Actions allowance (GitHub Free: $12 a
  month, about 2,000 Linux minutes; public repos run free: docs.github.com/en/billing/reference/product-usage-included).
- 11 Dec (cci): no public code repo yet (family not on the hub) but data must be private: put the code on a `code` branch
  of the private data repo; the data and the workflow stay on `main` and check out `ref: code` into `code/`. The bot's
  data commits and the code pushes never meet. A push to `main` during a bot run makes the bot's push fail: put
  `git pull --rebase` before the bot's `git push`.
- 11 Dec (cci): the `runner` context is not allowed in a job-level `env:`; the run fails in 0 s ("workflow file issue").
  Set such paths in a step: `echo "X=$RUNNER_TEMP/x" >> "$GITHUB_ENV"`.
- 11 Dec (cci): OCR on a GitHub runner: `apt-get install tesseract-ocr poppler-utils` (~30 s, tesseract 5.5.0); one page
  per CPU (`pdftoppm -singlefile -f n -l n` per page, `OMP_THREAD_LIMIT=1`) gives ~1.6 s per page on a private-repo runner.
  Keep the crawl's scans in `$RUNNER_TEMP` for the OCR step (no second download), and keep the gzipped text in the private
  repo: a parser change then needs no new crawl (cci `ocr.py --refresh-all`).
- 11 Dec (cdsco): the CDSCO NSQ and spurious alerts are plain GET JSON calls on cdscoonline.gov.in (`filteredNsqDrugTable?
  month=Oct-2026&source=All&tab=nsq`, one call = the whole month, from 2019-01): no PDF parsing. The answer is ISO-8859-1
  (decode UTF-8, else cp1252). States report late: the site changes past months (2026-06: 193 rows; the MedCheck copy in
  `medproc.cdsco_nsq` has 159). Re-read the last 3 months each week. Both CDSCO hosts answer the box directly, but GitHub's runners time out
  (90 s): pool `proxy="IN"`, and the GitHub mode runs from the box (`tools/refresh_data.sh`), not in a workflow.
- 11 Dec: before you collect a source that a `ws_*` copy has, compare the month counts with the site: equal counts let
  you skip those months (rule 1); different counts show where the copy is stale.
- 11 Dec: auto mode denied `gh repo create insightLegion/<name>-data --private`: prepare the data repo locally (git init,
  commit) and give trideep the one command to create and push it.
- 11 Dec: `scrape-check` runs only the first pool project of the family; check each other one with `--project NAME`.
- 11 Dec (neva): count duplicate record ids in the pilot output before you call it good. An id made from a row label can
  repeat (NeVA Haryana writes the mover, "A MINISTER", in the first cell; Rajasthan repeats "1" under each heading): 127
  records lost their own id. For list rows, the place in the list is the safe id.
- 11 Dec (neva): Actions job times: `gh run view --json jobs` has no step times; the REST call
  `repos/<o>/<r>/actions/runs/<id>/jobs` has `steps[].started_at`. After a cancel, the jobs that only waited in the queue
  show the wait as their duration: count only the jobs with a `runner_name`.
- 11 Dec (neva): trideep moved the neva code to `/home/trideep/NeVA-e-Vidhan` (the VS Code folder, branch `neva-scraper`)
  and had `~/work/neva` and `~/work/neva-data` removed. Do not make `~/work/neva` again.
- 11 Dec: the box has an Indian IP, GitHub's runners do not. A site that answers the box can still refuse the runners: look
  at the first `check` run (n_http 0, ~110 s an item = connect timeouts) before you build a GitHub-mode data workflow. In
  `check.yml`, run scrape-check only when a `curl -m 20` of the site answers (else a `::notice::`), so CI stays green.
- 11 Dec (trideep): for cdsco, Sarthak gave permission: CDSCO records are public data and go to the public repo
  `insightLegion/cdsco.gov.in-scraper` (`data/`). OCR is allowed for cdsco, on GitHub Actions. Indicator lists (name matches
  of firms) still stay out of public repos (right of reply first).
- 11 Dec (cdsco): no CDSCO host (cdsco.gov.in, cdscoonline, cdscomdonline, statedrugs.gov.in) answers a GitHub runner (US
  Microsoft IPs: timeouts); web.archive.org does. Without the hub (no pool proxies), the box fetches and the runner gets the
  files from a GitHub Release of the repo for PDF text and OCR.
- 11 Dec (neva): `scrape-check` gives the task `SCRAPE_MAX_HOURS = max(--timeout, 600)/3600` (default 600 s). A task that
  stops new claims some minutes before its time then fails "claims the queue items: 2 of 3". Give `--timeout` of at least
  items x item time + the margin (neva: `--items 3 --timeout 1500` for 4-5 minute items). It is a limit of the check only.
- 11 Dec (cdsco): big public lists can come in one GET. cdscomdonline.gov.in `viewListOfApprovedDevices` gives a whole
  device licence list (23-113 MB, 3-10 s, 187,468 rows in 4 calls); drugs@CDSCO `loadDrugApprovals?year=` gives a whole
  year. Look for such a call before paging. For a public repo, split big lists into files under 50 MB (GitHub warns at 50,
  refuses at 100): by year of issue.
- 11 Dec (cdsco): removing contact details for a public copy (rule 3): a bare "10+ digits" regex also eats plot ranges
  ("Plot No. 138-139-140-141-142"). What worked on 203k rows: a number after a phone label (Contact Number, Telephone No.,
  FAX, Tel, Phone number), plus bare numbers of 10+ digits in at most 3 groups. Count what is left before you publish.
- 11 Dec: `git push -q 2>&1 | tail -2 && break` always breaks (tail's status): a push that lost a race looked done. Use
  `if git pull -q --rebase && git push -q; then break; fi` in retry loops; Actions and a box job pushing to one branch race.
- 11 Dec: auto mode denied installing a user crontab on the box (`crontab -`) on my own initiative. Write the line in the
  README and the report; after trideep sent the line back, the install worked. Put `PATH=/usr/local/bin:/usr/bin:/bin`
  above it (`mybucket` is in /usr/local/bin), and test the tools with `env -i HOME=$HOME PATH=... sh -c '...'`.
- 11 Dec (cdsco): for medical-procurement links, CDSCO's rule 84AB brand list (`cdscoonline.gov.in/CDSCO/
  loadRule84abBrandNames?searchText=`, empty text = all 110,608 rows in one call) gives firm, State manufacturing licence
  number, generic name and brand. A licence number in a tender or NSQ text is a stronger indicator than a name (still not
  rule-7 certain). Data: `insightLegion/cdsco.gov.in-scraper` `data/brand-names.jsonl`.
- 11 Dec (cdsco): with `concurrency: {group: X, cancel-in-progress: false}` GitHub keeps one running and one waiting run;
  each new push cancels the waiting one ("cancelled" in the list is normal). So each run must do all outstanding work, not
  only its own push's (cdsco `text.yml` reads every file without text). A `gh run watch` on a waiting run ends with exit 1
  when a newer push replaces it.
- 11 Dec (neva): Indian PDF text from pdftotext is often wrong, so check it before you trust it. Seen on NeVA: (1) fonts
  without a Unicode map give no body text, only the running header (HP debates, DVOT-Yogesh): count letters per page (<200 =
  OCR), not only the script; (2) old fonts give Latin letters (Kruti Dev) or Latin-1 letters (Tamil 'ªõOf´'); (3) broken
  maps give U+FFFD and doubled vowel signs ('பே�ரவைைத்': remove them); (4) drawing order: vowel signs before their consonant
  ('িবচািৰ', Assam debates, Tamil budget): a vowel sign at a word start never occurs in Unicode text: OCR those PDFs.
  Code: `pdf_text.py` in insightLegion/NeVA-e-Vidhan.
- 11 Dec (Claude Code tool input): a `\uXXXX` escape of a non-ASCII character in a tool call becomes the character before
  the command runs (ASCII escapes stay). To write an escape into a file, build the backslash (`chr(92) + "u0900"`).
- 11 Dec (neva): a GitHub release has no limit on its total size (2 GiB a file), and the workflow's GITHUB_TOKEN can write
  it: a store for PDFs that needs no key in GitHub. All NeVA house sites are one IP (45.127.75.72); the PDFs are on
  cms.neva.gov.in (45.127.75.73): count parallel jobs per IP, not per host name.
- 11 Dec (cci): a push of yours to a data repo while its workflow is between `git pull --rebase` and `git push` makes the
  bot's push fail ("cannot lock ref"), and the next steps are skipped. In each commit step, push in a loop
  (`for i in 1 2 3 4 5; do git pull -q --rebase && git push -q && exit 0; sleep 10; done; exit 1`), and let every commit
  step push, so a commit that an earlier step could not push goes up too (cci-data `crawl.yml`, cci-pdfs `mirror.yml`).
- 12 Dec (cdsco): `echo "\copy ..."` in a `sh` (dash) script prints nothing: dash's `echo` reads `\c` as "stop output",
  so psql got no `\copy` line and loaded 0 rows with no error. Use `printf '%s\n' "..."` for psql meta-commands.
- 12 Dec (cdsco): to move a family built in a personal repo into `s1d-labs/<family>` (made from the template, 1 commit):
  `git remote add family …; git merge --allow-unrelated-histories -X ours family/main`, remove the template's leftovers,
  then push (no force). Copy the GitHub Releases too (`gh release upload` from the box cache), and change any default
  repo name in the code (`GH_REPO`, `GITHUB_REPOSITORY` fallbacks).
- 12 Dec (cdsco): a box fetch job without a 5xx limit kept calling cdsco.gov.in through 34 min of HTTP 503 and marked
  676 documents as done. Stop after a few 5xx in a row, and do not count 5xx errors as done.
- 12 Dec (cci): moving a family's code from a personal repo to the new `s1d-labs/<family>`: the hub's "Initial commit" has
  the template's tree, so build the history on it with `git read-tree -u --reset <old commit>` + `git commit` per group
  (dates kept with GIT_AUTHOR_DATE / GIT_COMMITTER_DATE). The push is then a fast-forward, no force-push.
- 12 Dec (cci): the GitHub API limit (5,000 an hour) is per user and all sessions share it; on 12 Dec it was at 0. Plain
  git over HTTPS (clone, fetch, push) does not count against it: use git when the API is out.
- 12 Dec (parliament): `doc-ocr-parliament` texts (`text/<hash>__ls18-s4-U957-10.02.2025.txt.gz`) are in Sarthak's family
  bucket (families doc-ocr, parliament): the box key cannot read them. The source PDFs (`parliament-docs` `url`) answer the
  box directly; page 1 pdftotext gives the question (member line to "ANSWER", case-insensitive: "BE PLEASED TO / STATE:").
- 12 Dec (OpenSansad): `myneta-sansad` LS rows are one per member and term, names with no honorific; RS rows are
  "Surname, Shri First" with `start`/`end`/`sitting` and no term (some `end` values are stale: a member who moved to the LS
  keeps an open RS row). Match RS question names against members sitting on the question date. Name rules that took the
  unmatched rate to 0: strip honorifics and "(...)", strip -bhai/-ben/-kumar, joined words in any order, initials (with
  one shared word that is not a common surname like Singh), fuzzy 0.85; read every non-exact match.
- 12 Dec (OpenSansad, trideep): nothing from OpenSansad goes to `ws_trideep`; results are files on the box
  (`~/data/opensansad`), copied to the bucket (`from-box/opensansad/`), and code plus public-data tables in the public repo.
- 12 Dec (OpenSansad): Lok Sabha and Rajya Sabha question text is on Hugging Face: `opensansad/lok-sabha-qa` (CC-BY-4.0,
  LS 16-18 to April 2026) and `anudit/rajyasabha-qa` (MIT, RS to April 2025). They agree with the hub records (same
  dates, subjects, members; text overlap 0.94-0.97). Later LS 18 text: sansad.in PDFs (hub `pdf` field) answer the box.
  TCPD-IPD (qh.lokdhaba.ashoka.edu.in) did not answer from the box or the Indian proxy.
- 12 Dec: with no Anthropic API key, Haiku labels come from Claude Code subagents (`model: haiku`): about 100 questions
  per agent, ~130k agent tokens each. Fine for a teacher sample (ParlaCAP method), not for 160k questions.
- 12 Dec: auto mode blocks `git -c core.hooksPath=/dev/null commit` ("undermining oversight"). Commit normally.
- 13 Dec: the box kills a process at 12 GB with no message (exit 137, empty log). Long jobs must save checkpoints and
  must not run beside another big job. `/usr/bin/time` is not installed.
- 13 Dec: a student classifier (argmax) under-counts a rare class (urban: recall 0.77, rate 6.5% vs teacher 8.2%).
  For counts, calibrate per stratum to the teacher rate, and check out of fold (OpenSansad `student.calibrate`).
- 13 Dec: LS question text (LS 17-18, 95k PDFs, OCR) is already in scrape_hub `doc-ocr-parliament` (text files in the
  hub bucket). Use it; do not fetch sansad.in PDFs again. OpenSansad tables go to ws_trideep schema `legislative` with
  pointers to hub records only (trideep, 13 Dec: no duplicates of data other members have).
- 13 Dec: an Opus review that shows the first coder's label anchors: it fixed urban over-calls but changed purpose on
  only 4% (blind Opus disagreed on 25%). For a fair check, label blind. Repo renamed indic-legislative-research.
- 13 Dec: trideep approved: old ws_trideep os_* tables dropped; Claude tmp scratch dirs idle >24 h deleted;
  transcripts >7 days deleted, cleanupPeriodDays 7; plugins superpowers, playwright (duplicate of the user MCP) and
  skill-creator (duplicate) disabled (backup ~/.claude/backups/settings.json.2026-12-13). NeVA e-Vidhan session
  (MLA questions) got a handover; MLA rows go into ws_trideep.legislative with house 'VS-<state>'.
- 13 Dec (collegedoor): each `psql -d <db>` to a new database leaves an idle connection of the role open for about 3 minutes
  after psql exits. A loop over all `ws_*` databases hit "too many connections for role" at the 9th. Scan at most 2 databases,
  then wait until `pg_stat_activity` shows them closed.

- 13 Dec (collegedoor): the hub matches the repo name with case: a family repo created as `s1d-labs/CollegeDoor` got 403
  "only s1d-labs/collegedoor ... may do this" on setup. `gh repo rename collegedoor -R s1d-labs/CollegeDoor --yes` fixed it
  (scrape-check prints an INFO line about the name; read it).
- 13 Dec (collegedoor): AISHE (pdf.aishe.nic.in) API values are AES-encoded in the browser with a fixed passphrase from the
  public JS (no login): `crawl.py` `aishe_enc` in s1d-labs/collegedoor. nirfindia.org answers 403 to short User-Agents (also
  to the hub's probe): send a full Chrome UA, no probe. nmc.org.in answers GitHub runners.
- 13 Dec (collegedoor): with one task and a `payload.kind` switch, pool jobs that started before a merge claim items of a
  new kind and crash (`KeyError`), and each crash adds an attempt. Fail the item with a clear error for an unknown kind, and
  expect a few failed attempts after each merge that adds a kind.
- 16-22 Dec (OpenSansad, trideep): keep every row and source (split a file past GitHub's 100 MB into parts; never drop data
  for size). A dashboard tab shows only after all its data is in, under the loader. Named research stays in the private repo
  and behind the team sign-in, never on a public host. For the Sansad MCP, Nikish decides what it shows (card #175).

## cci, 13 Dec 2026: tender data for an investigation
- `eprocure.bid_index`: `awarded_value` is mostly null; use `flags & 2` for an award and `left(tender_id,4)` for the year.
- GePNIC org codes (MKTHO, CILHQ) are not in `tender_facts` / `org_index`; map them to a portal through `bid_projects` (pid).
- Agents that extract facts from orders: give each one its own output file; shared helper files in one scratch folder get overwritten.
- Fixed-layout HTML tables: no `white-space:nowrap` on the first column, or long text runs into the next column.
- Reddit (2026-12-13): reddit.com JSON gives 403 to the box; PullPush has a Cloudflare check; Arctic Shift search times out (422) but its id calls work (`/api/comments/search?link_id=`). Apify actor red_crawler/reddit-search is free (compute only): 48 searches of 250 posts cost USD 0.065.
- 13 Dec (collegedoor): a pool job of another member that runs old code can crash on a new kind and keep sending heartbeats:
  its claims stay held for hours. Do not touch it (rule 5); run the items once on the box with `crawl.py --local` if needed.
- 13 Dec (collegedoor): NAAC SSR and AQAR reports are on the colleges' own websites (assessmentonline.naac.gov.in times out).
  The text has fixed metric wording (SSR "5.2.1.1 Number of outgoing students placed year - wise", AQAR "5.2.1 - Number of
  outgoing students who got placement during the year"). AQARs also hold staff names and phones: keep the counts only.
- 13 Dec (collegedoor): a regex for a count after a heading must refuse "5" from the next heading "5.2.1.1": use `(\d+)(?![\d.])`.
- 13 Dec (collegedoor): `python -I script.py` also drops the script's own folder from sys.path (no `import parse`). To run a
  repo script with an untrusted cwd, use `python -E -s /abs/path/script.py`: the cwd is not on the path for a script run.
- 13 Dec (collegedoor): college websites from AISHE: many are dead or a server default page, some sit behind a Cloudflare
  check (a gate, rule 2). Record the reason per site; do not retry.
- 13 Dec (collegedoor): Avanti Fellows (github, CC BY 4.0) has a counselling-name to AISHE-code crosswalk and state cutoffs.
- 13 Dec (collegedoor site): a CSS `transition: transform` on an element that GSAP animates fights GSAP (stuck at scale 0).
  Let GSAP own the property. Add `?v=<sha1[:8]>` to app.css/app.js in the build: browsers keep old copies.
- 13 Dec (collegedoor site): a one-column grid needs `minmax(0, 1fr)`, not `1fr`: a wide table or nav makes `1fr` grow past
  a phone screen. Check `scrollWidth > innerWidth` at 390 px for each page.
- 13 Dec (collegedoor): automatic name matches of JoSAA institutes to AISHE gave 3 wrong pairs of 135 (IIT BHU, IIT ISM,
  NIELIT). Keep a hand-checked name map for the national institutes and skip the ambiguous ones.
- 13 Dec (collegedoor): UGC and fee lists put the town in the address, AISHE puts it in the name. A second match try with the
  address town added to the name (skip parts with road/near/campus) took UGC matches from 4,486 to 7,317; 19 of 20 sampled were right.
- 13 Dec (collegedoor): a test that needs a site-only package (rapidfuzz) fails in the family CI: `pytest.importorskip` it.
- 13 Dec (collegedoor): a fuzzy name score (token sort >= 90) passes "Sai School of Pharmacy" = "School of Pharmacy" and
  "Hari Institute" = "Dharam Institute". Check that the first proper word of each name is in the other. Checking every word
  instead dropped 27 right joins for 3 wrong ones. Let initials, close spellings, "X's" society prefixes and number prefixes pass.
- 13 Dec (collegedoor): when filtering fuzzy candidates, test only the winner. Filtering before the "one clear winner" test
  hides the doubt between close candidates and picks a wrong one.
- 13 Dec (collegedoor): geocoding colleges for free: Wikidata P6392 (AISHE code) gives exact places for ~4,500; the public
  Overpass server refuses big queries ("at capacity"); GeoNames IN.txt gives towns. Accept a town only when two address
  words agree within 25 km, or the name is unique near the district centre.
- 13 Dec (collegedoor site): a static site caches its JSON in the browser: add a hash of all data files to every data URL.
- 13 Dec (collegedoor): pci.gov.in list pages return the whole list as JSON to the header `X-Requested-With: XMLHttpRequest`.
- 14 Dec (collegedoor): campus coordinates for free: (1) the hub's `pmgsy-reports-facilities` has field-GPS "Degree College" and
  "ITI" points with names (rural colleges OSM lacks); (2) college sites embed Google Maps (`!2d<lon>!3d<lat>`), about 4 of 9 live
  sites, home or contact page; (3) AISHE DCF PDFs that colleges post give lat/lon with the AISHE code (exact join; the form also
  has officers' phones, keep only the fields you need). A hub probe can get 403 while workers through the proxies get 200.
- 14 Dec (collegedoor): pub.s1d.me shows HTML in a sandbox with no `allow-forms` and an opaque origin. A one-file page must:
  inline its data (fetch shim), call `onsubmit` handlers on click/Enter itself, and wrap `history.replaceState` in try/catch.
  A `<base href>` to a GitHub Pages copy keeps links working; Pages sends `Access-Control-Allow-Origin: *`.
- 14 Dec (collegedoor): `pkill -f "<pattern>"` inside a Bash call matches that shell's own command line and kills it. Kill by PID.
- 14 Dec (collegedoor): JEE shift cutoffs from crowd score counts (leave one shift out, 8 tiers): crowd score at the same upper share
  plus a mean offset beats AlphaJEE v6a for April 2026 (1.43 vs 1.58 marks; 1.34 mixed with v6a), not for January (4.32 vs 2.76).
- 14 Dec (collegedoor): MCC NEET-UG result PDFs (mcc.nic.in archive-ug, current-events-ug) parse well with pypdf layout text
  (pdftotext -layout merges cells with one space). Split cells on 2+ spaces, then 3+ when a name has a double space; give wrapped
  text to the column with the nearest centre; ranks can be fractional (13767.5). Round 2/3 files show every round side by side,
  without the category of earlier seats: join each round's own file on rank. Some files have roll numbers: keep only totals.
- 14 Dec (collegedoor): AlphaJEE's tools post to digiadvanced.com, which no longer exists (NXDOMAIN, 2026-12-14). Its research
  site has only cutoff tables and one candidate's responses (not usable).
- 14 Dec (collegedoor): MHT-CET cut-off PDFs (fe2026.mahacet.org lists 2023-2025, 2026 on cappublicdocs2026 blob) need pdftotext -layout:
  pypdf drifts ~1 char per column. Categories can be empty in a stage: map each "(percentile)" to the nearest header centre.
  2023 lists drop leading zeros of institute and choice codes. WBJEE OR-CR: admissions.nic.in/wbjeeb/.../orcrreport.aspx?boardId=1341124/5/621 (2024/25/26), one GET.
- 14 Dec (collegedoor): a pool runner job keeps the family code it checked out at its start (hours). New kinds fail there as
  "unknown kind": give new projects `reset_failed` and run Setup again after old jobs end.
- 14 Dec (collegedoor): state cut-off PDFs (KCET, ACPC Gujarat, Gujarat UG medical, Bihar BCECEB) read best from `pdftotext -bbox`
  word positions: a value goes to the nearest header column (right edge for right-aligned numbers). Wrapped cells are centred on
  their row line, so a row takes as many wrapped lines below as it has above (ACPC, KEAM). Header words move between files of one
  board ("Cat_Name"/"Cat_Code", "CATEGORYUR" merged): find columns from the data where you can. KCET lists include mock and
  provisional rounds (read the title); old files can go 404 the same day. KEAM: key colleges by code, names change between years.
- 14 Dec (collegedoor): admissions.nic.in has a JSON service for every board's OR-CR: `.../ecounsapi/admissionapi/api/cmsservice.asmx/
  getAgencyBoardInfo` (220 boards) and `getConfiguredORCRInfo?boardId=<agency3><board2><yy>21` with header `Content-Type:
  application/json`; answer `{"d":"<json>"}` ("" = nothing published). Ranks >= 1e6 can come as "1.07888e+006" (digits lost).
- 14 Dec (collegedoor): CLAT allotment PDFs end with an official "Cut-Off Rank Table" (seats, AIR and category-rank cut-off per
  reservation): read only that, never the admit-card rows. IMU CET lists carry names: aggregate in memory, do not upload the PDF.
  www.imu.edu.in omits its Entrust DV TLS Issuing RSA CA 2 intermediate: ship the public PEM and pass it to ca_bundle().
- 14 Dec (collegedoor): MP DTE OPCL PDFs come in 3 tables in 3 years; a fixed "below the header" y cut dropped the first wrapped
  line on pages where the table starts higher and shifted every later fragment by one row. Take the header bottom per page.
- 15 Dec (collegedoor): placement data beyond NIRF: the college-site crawl had found placement links for 3,111 of 20,451 sites
  but never read them (placement PDFs ranked below the fetch cut). A sample of 54 pages gave tables on 6: most pages are text,
  posters or photos. Tables come as one row per student (company, pay, course), per company, per year or per course. Count
  students, never keep names. In PDF lists a shifted row puts the serial number in the pay column: accept a bare number as pay
  only when the header gives the unit (LPA, lakh). Band institutions (NIRF rank 101+) have no data PDF linked on nirfindia.org,
  and the site answers 403 to the box: do not probe unlinked PDF addresses through a proxy (that is getting around a block).
- 15 Dec (all): the auto-mode classifier refuses: TLS verification turned off in a sample script, `pkill -f`, and a proxy probe
  after a 403. Keep verification on (count a bad certificate as an error), stop by task id or PID.
- 15 Dec (collegedoor): after the full placement-web crawl (3,111 colleges, 417 with a table), 7 student lists had a highest
  pay 22x-56x their median (96 LPA with median 1.8): serials or misread cells. Lists keep only stats, so the record cannot be
  fixed later; the build hides highest/average above 20x and keeps the median. Check pay outliers before publishing a crawl.
- 16 Dec (collegedoor): fee pages on college sites (fee-web). Sample of 41 fee links: 8 gave tables; most fee PDFs scanned.
  Store a fee table as label column + fee columns with their page headers (course rows or fee-head rows), not a fixed schema.
  "fee" in a page hint passes every table on an FRA proposal PDF (income, lab costs, pay scale): the table's own header or
  most fee-row labels must name a fee, and headers about collected/income/cost/salary are skipped. Match \bfees?\b, not
  "fee" (feedback, breastfeeding). A college already in a queue keeps its item: re-made link files add only new colleges.

## 10. Put an app on apps.s1d.me (Coolify), step by step (trideep, 18 Dec 2026)

The team doc is `/usr/local/share/team-docs/27-apps.md`. These are the exact steps on the screens of Coolify v4.7.12, done once
from start to finish with a pasted Dockerfile. This repo is public: write no password, key or access code here.

### 10.1 Sign in

1. Open https://apps.s1d.me. The team sign-in page (id.s1d.me, "Sign in to the team") opens first. The first load can take
   10 seconds or more with only the background picture: wait for the form.
2. Type the username (`trideep`, not the email). Press Enter. The password box comes on the next screen.
3. Type the password. Press **Continue**.
4. Coolify then shows its own login page with Email and Password. **Do not fill these in.** Click **Id.S1d.Me** below
   "Or continue with".
5. On the first sign-in, pick the team **members**. Later, the top left corner must show `members`.
6. Close the pop-ups ("Love Coolify?", "No notifications enabled"). They can cover buttons.

### 10.2 Before you start

- The app must listen on one port on all addresses (`0.0.0.0` or `:80`), not only on `localhost`.
- Test the image in the box first: `docker build -t x . && docker run --rm -p 127.0.0.1:8899:80 x`, then `curl -I localhost:8899`.
  A Dockerfile with `COPY <<'EOF'` needs BuildKit: `sudo apt install docker-buildx`.
- Pick the name: `<app>-trideep.s1d.me`. Other names get no DNS record. A short name such as `<app>.s1d.me` needs Sarthak.

### 10.3 Make the app

1. **Projects** (left) > **trideep** > **production** > add a new resource. The page "Choose a resource" opens.
2. Click the row of the type:
   - **Dockerfile**: paste one file, no Git. It cannot `COPY` files from a repo, only files written inside it.
   - **Public Git Repository**: paste the repo address.
   - **Private Git Repository (with Deploy Key)** or **Git Repository (with GitHub App)**: for a private repo.
   - **Docker Image** or **Docker Compose**: for a ready image or more than one container.
3. For Dockerfile: paste the text in the editor. Check that the indents did not change. Click **Create Application**.
   This does not start the app; the status is "Exited" until the first deploy.
4. On **General**, change **Name** from `dockerfile-<random>` to the app name. Click **Save changes** in the bar that appears.
   Without that click the change is lost.

### 10.4 Set the address

1. Open **Domains** (left). There is one row with a random `sslip.io` address.
2. Click **...** at the end of the row > **Edit**.
3. **Protocol**: `http`. Keep it `http`: Cloudflare gives visitors https, and `https` here stops the app from answering.
4. **Domain**: only the host name, `<app>-trideep.s1d.me`, without `http://`.
5. **Port**: leave it empty if the "Internal port" column shows the right port (it comes from `EXPOSE`). If not, type the port.
6. Click **Save**. Wait for "Domain updated" and the green "DNS matches".
7. **A second name** (Coolify v4.7.13, 21 Dec 2026: sansad.s1d.me for the app `sansad`): Domains > **+ Add Domain** > Protocol
   `http`, Domain `<name>`, Port `80` > **Save**, then **Redeploy**. Coolify also adds `www.<name>` by itself. The app answers on
   the new name after the restart (the first minute shows "The dashboard is starting").

### 10.5 Add secrets and settings

1. Open **Environment Variables** (left) > **+ Add**.
2. Type **Name** and **Value**.
3. For a secret, change **Build time** to **Not available during build**. Otherwise the value can stay in the image.
4. Keep **Runtime** on "Available in the container".
5. If the value contains `$`, change **Interpolation**, or Coolify replaces the `$...` part.
6. Click **Add Variable**. Do this again for each one.
7. Keep "Environment values in logs" on **Hide all values**.

The app can reach the internet and the team Postgres (host `172.18.0.1`, port 5432). It cannot reach this box, so data must come
from the bucket, the database, or the image. Give it a read-only key.

### 10.6 Deploy and check

1. Click **Deploy** (top right). The log page opens. Wait for **Finished** and "Rolling update completed".
2. The status must be **Running**. "(no healthcheck)" beside it is normal if you did not set one.
3. Open **Runtime Logs** to see the output of the app itself. A deploy can finish while the app still has an error.
4. **Wait about 3 minutes before you open the address.** Until the DNS record exists, it shows "nothing lives here", and Cloudflare
   can keep that 404 for some minutes for each file you asked for. If one file stays 404, wait and reload.
5. Open `https://<app>-trideep.s1d.me` in a private window. The team sign-in must come first. Then sign in and test the app.
6. From the box: `curl -s -o /dev/null -w '%{http_code}\n' https://<app>-trideep.s1d.me`. `302` = live behind the sign-in,
   `404` = no DNS record yet, or a wrong name.

### 10.7 Change it later

- A change to the Dockerfile, a variable or the domain works only after you save it and click **Redeploy**.
- Only signed-in team members can open the app. A public app (no sign-in) is not available yet.
- To remove it: **Danger Zone** (left). The DNS record goes too. (Not tested.)

### 10.8 When it does not work

| You see | Cause | Do this |
|---|---|---|
| "nothing lives here" | The DNS record is not there yet, or the name is wrong | Wait 3 minutes; check the name in Domains |
| The address never answers | The domain is `https`, or the port is wrong | Set `http`; check "Internal port" |
| The status goes back to "Exited" | The app stopped | Read Runtime Logs |
| The app says that a key or variable is missing | The variable is not set, or you did not redeploy | Check Environment Variables, then Redeploy |
| Coolify asks for an email and password | This is Coolify's own login | Click **Id.S1d.Me** |

## 11. Card prompts for new sessions (trideep, 23 Dec 2026)

Each card that trideep took on 23 Dec has its own repo under `insightLegion` (clone it from GitHub) and a start
prompt. A new session opens the repo folder, reads this file first, then the repo's README (the brief and the prompt).

| Card | Work | Repo |
|---|---|---|
| #122 | Janaagraha 1: city laws, policies, guidelines, notifications | `citylaws` |
| #155, #123 | Janaagraha 2: a city's spending chain, plan to payment (Bengaluru first, with ronik) | `cityspend` |
| #13 | My Area: one page per ward (Delhi MCD first) | `myward` |
| #25 | Bihar polling booths 2025 against 2018 | `boothdiff` |
| #16 | Investigation harness: the Aurobindo Marg case as the first test | `casebench` |
| #14 | Web health lane A: daily passive report from the archive | `webhealth` |
| #12 | Data health: an owner for each stale family | `famwatch` |
| #20 | Disk growth rate of scrape_hub and the civic reload | `diskwatch` |

Rules for these sessions:
- Move the card to Doing at the start; comment at milestones only (section 2.1); Review when a result is ready.
- Heavy work goes to Dhanush's machine, files to the bucket (section 1.1). Database: at most 2 connections (section 5).
- Janaagraha is a partner: a draft for them goes to trideep first, never straight to them.

