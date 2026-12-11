# Family blocks

Paste one block below the prompt in `SESSION-PROMPT.md`. Each block opens one session.

- Blocks marked **new family** need the family added first on scrape.s1d.me → Runners → Families. If it is not added, the
  session builds a local draft.
- Blocks marked **PR only** extend a family that another member owns. My GitHub account (insightLegion) has push access only
  to `contractor-registration` and `medical-procurement`.
- The plan behind these blocks: https://pub.s1d.me/p/scraper-families-the-next-set-proposal-2026-12-10. Its section 3.4 has the
  catalogue codes.
- The counts are from 2026-12-10. Check them again: they change.

---

## Priority 1

### `neva`: state assembly business (new family)
- **Source:** NeVA, the e-Vidhan system of the state assemblies (catalogue L03). It has 78 hosts (`<state>.neva.gov.in`), and about 21 of them have much data.
- **Goal:**
  - questions and answers, debates, bulletins and papers laid, with dates, members and ministries;
  - a platform family: one scraper, one config row for each assembly.
- **Already in the lab:**
  - `delhi-sites-assembly` (4,975 records, Delhi only);
  - `civic-officials` reads only the member lists;
  - `parliament-ls` (95,268) and `parliament-rs` (279,415) are the model to follow for record shape.
- **Watch out:** the `cms*.neva.gov.in` content systems need a login. Do not use them. Use only the public pages.
- **Also check:** start with 3 assemblies as a pilot, then all hosts.

### `debarment`: firms banned by buyers (new family)
- **Sources:**
  - ministry banning orders: MoD, Railway Board and RDSO, CPWD, NHAI, MoRTH (D02);
  - state PWD debarment lists.
- **Goal:** one record for each order: firm, PAN or GSTIN if printed, buyer, start and end dates, reason, and the PDF in the bucket.
- **Already in the lab** (do not collect these again):
  - `contractor-registration-banlists` (481);
  - `contractor-registration-banlists-in` (376);
  - `world-bank-debarred` (1,534);
  - `ws_trideep.medproc.blacklists` (228);
  - `ws_trideep.dda.debarments` (42).
- **Watch out:** the GePNIC "Debarment List" pages belong to the `gepnic` family. Leave them to the gepnic block.
- **Also check:** keep a period table (ban from, ban to), so that awards during a ban can be found later.

### `cci`: Competition Commission orders (new family)
- **Source:** cci.gov.in orders (D06).
- **Goal:** the orders on bid-rigging and cartels, with case number, date, the firms named, penalty, and the PDF.
- **Watch out:** the firm names in the orders are prose. Link a firm to a CIN only on an exact ID, not on its name.

### `cdsco`: drug quality and licences (new family)
- **Source:** cdsco.gov.in (F19): "Not of Standard Quality" (NSQ) and spurious drug alerts, and manufacturing licences.
- **Already in the lab:**
  - 6,155 NSQ alerts for 2019-01 to 2026-06 in `ws_trideep.medproc.cdsco_nsq`, loaded from the MedCheck data set (CC0);
  - no family collects them.
- **Goal:** the monthly NSQ lists from 2026-07 on, from the source PDFs, and the licence lists. Match the manufacturers to the
  `medical-procurement` suppliers.
- **Watch out:** the PDF tables change their layout across years. Test the parser on several years.

### `rates`: unit-rate books to test prices (new family)
- **Sources:**
  - state Schedules of Rates: PWD, WRD, RWD, PHED (B02);
  - the Railways USSOR, the MES SSR and the MoRTH Standard Data Book (B03);
  - Agmarknet (B09). Agmarknet gave HTTP 403 to the catalogue check.
- **Goal:** item code, description, unit, rate, region, edition year.
- **Watch out:**
  - Many rate books are scans. OCR runs on the runners through the `doc-ocr` family (PR only), not on the box.
  - Start with one state's PWD Schedule of Rates.

### `gepnic` follow-ups (PR only, the owner is sarthak)
- **Already in the lab:** all 45 portals have records up to 2026-10-25, about 17.6 million.
- **Base your work on** PR s1d-labs/gepnic#3 (branch `new-front-end-reader` on the fork `insightLegion/gepnic`).
  - That PR reads the new front end (1.09.24) with the captcha CNN.
  - Read its `docs/NEW-FRONT-END.md` and `docs/CAPTCHA-SOURCES.md` first.
- **Goal**, in this order:
  1. Find the calls of "Tender Status" and "Results of Tenders" (AOC) on the new front end, and port the status crawl
     (`scrape_organization.py`). Find the calls with a browser on one portal through `myproxy`.
  2. Find the document download call.
  3. Read the "Debarment List" page.
  4. Add the 33 PMGSY tender portals (`pmgsytenders*`) to `data/gepnic_portals.json`. They are low priority: their awards are
     already in the hub from PMGSY OMMAS (208,050 works).
- **Watch out:**
  - Do not run gepnic production yourself.
  - Open tenders are paused by the owner's decision of 2026-10-26.
  - Tests offline, and only a few live calls through `myproxy`.

---

## Priority 2

### `ireps`: railway tenders (new family)
- **Source:** ireps.gov.in (P11): tenders, e-auctions, reverse auctions. The railways are a big buyer that we do not have.
- **Already in the lab:** `contractor-registration/tools/ireps_vendors.py` exists. It is on hold because it needs a person to sign in.
- **Watch out:** the public tender search may ask for a mobile OTP. If it does, stop, because an OTP is a gate. Then look for
  public award lists or archives instead.

### `state-tenders` additions (PR only)
- **Sources:** Rajasthan SPPP (sppp.rajasthan.gov.in) and Karnataka KPPP (kppp.karnataka.gov.in, a web app with JSON calls).
- **Already in the lab:**
  - Rajasthan eProc on GePNIC: `gepnic-eproc-rajasthan`, 1,037,339 records;
  - `state-tenders-ap` 849,959, `-ts` 672,152, `-bihar` 103,719, `-gujarat` 58,997, `-cg` 716.
- **Watch out:**
  - The SPPP home page has a captcha and a login form. Use only the public pages.
  - Check which SPPP records are not already on eProc.

### `scheme-dashboards`: Jal Jeevan, Swachh Bharat, Smart Cities (new family)
- **Sources:** ejalshakti.gov.in (G08), sbm.gov.in, smartcities.gov.in.
- **Goal:** works by village or city, with the implementing agency, cost and status.
- **Watch out:**
  - The data-rich list marks ejalshakti with a captcha. A captcha may be solved, but a new model is needed for it.
  - Collect village and agency data only, not beneficiaries.

### `district-courts`: eCourts district courts (new family)
- **Source:** services.ecourts.gov.in and the 724 S3WaaS district court sites (J04). They need one captcha for each search.
- **Already in the lab:**
  - High Courts `court-judgments-hc` (18,464,335) and `court-judgments-hc-cases` (796,960);
  - Supreme Court `court-judgments-sc` (38,397);
  - NCLT orders 427,544;
  - `pwd-delhi-court-cases` 2,149.
- **Goal:** cases where a company or a government body is a party. Search by party name only for firms that are already in our
  tender and company records.
- **Watch out:**
  - This needs a new captcha model and a training script. The gepnic repo has none. Build the labelled set first.
  - Do not collect cases between private individuals.

### `tribunals`: NGT and consumer commissions (new family)
- **Sources:** NGT orders (J06) and e-Jagriti consumer commissions (J07, with a captcha).
- **Goal:** orders against firms and government bodies, with the PDF.
- **Watch out:** the same party limit as `district-courts`.

### `development-banks` (PR only, to `world-bank`)
- **Sources:** contract awards in India from AIIB and NDB. ADB is behind a Cloudflare check, so look only for its data downloads.
- **Already in the lab:** `world-bank-contracts-india` (35,024) and `world-bank-debarred` (1,534).

### `site-watch`: notice when a source site changes (new family, or a task in `archive`)
- **Goal:** each day, record the version string and a fingerprint of the main page of every family's sources. For GePNIC, the
  footer gives the version (1.09.24).
- **Why:** GePNIC changed its front end, and the old poll read the error page as "0 organisations", a success. A run that
  reads nothing where the last run read something must fail.

---

## Priority 3 (one session each, research first)

| Block | Sources | Already in the lab |
|---|---|---|
| `government-orders` | AP GOIR, UP Shasanadesh, other state GO sites (G09) | no |
| `enforcement-press` | CBI and ED press releases (A05), PIB (L04) | no |
| `environment` | parivesh.nic.in clearances and EIA consultants (F28), needs `proxy="IN"` | no |
| `mining` | IBM, state mining portals, MSTC e-auctions, coal and mineral block auctions (F27, P15, P16) | P16 only as page captures in `archive` |
| `ngo` | NGO Darpan, FCRA, the CSR portal (F24, F25, F26) | no |
| `bulk-reference` | OpenSanctions, GLEIF LEI (D10, F09): bulk files, no scraping | no |
| `psu-tenders` | ONGC, NTPC, BHEL, SAIL, BEL own portals (P12) | GePNIC PSU portals only (`gepnic-eprocurentpc`, `-eprocurebhel`, `-eprocurebel` and others) |
| `audit-reports` | PAC, COPU and Estimates Committee reports (A03), Local Fund Audit (A09) | `cag` has the CAG reports |
| `id-lookups` | GST (F10), EPFO (F15), Udyam (F12), DGFT (F17), FSSAI (F18): one captcha for each lookup, only for IDs already in our records | `s1d-labs/epfo-pf` exists with template code only. Udyam may ask for an OTP: then stop |
