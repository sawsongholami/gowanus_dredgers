# To do

Running to-dos and open questions for this repo (rule 22 in the user manual). Ticked tasks
move to Done at the bottom when a session closes out (rule 30). Decisions go in
[decisions.md](decisions.md); how the code works is in the [README](README.md). Items were
moved here from the README's "Remaining work" on 2026-12-11.

## Publishing and ownership (with the project lead)

A call is proposed for the week of 2026-12-14 to settle the first and the hosting items
together.

- [ ] **Publishing OK for the Duro and CWQT data.** Publishing either dashboard waits on
  it. Asked 2026-11-11, still unanswered: whether CWQT's data can be published, or
  SwimmableNYC and Billion Oyster Project need asking first. See "Operating notes" in the
  README for what is and isn't public.
- [ ] **The club reads the chart pages before they go public** (project lead,
  2026-11-11). The lead is collecting the board's feedback in a doc (2026-11-24): ask for
  it. The Dec 3 board presentation was cancelled, and a feedback station was planned for
  the Dec 6 end-of-season party.
- [ ] **Confirm the About page's figures.** The page is already public. It carries the
  partners' draft website copy (the "Dashboard / Website Copy" tab of the SOW doc); its
  figures (CSO gallons, apartment counts, tank sizes and dates, the August 2024
  flushing-tunnel jump) are theirs and unchecked against a source. Asked Arpan,
  2026-11-11.
- [ ] **Shared board account or named accounts?** (open question for the maintainer).
  The club's shared Dredgers Google account was added as a viewer on 2026-11-20 so the
  lead can show the board. Named accounts per board member would let access be seen and
  removed per person.
- [ ] **Refresh the static page's data automatically.** Waits on the publishing OK: its
  data file summarises the Duro and CWQT data, and the only places a scheduled job could
  put it (a commit to this public repo, or a public host) would publish it.
- [ ] **Move the hosting accounts to Urban Data Response (UDR).** As of 2026-11-03 the
  GitHub repo, Render (billed to the maintainer's card), Supabase and the Google Cloud
  project all sit in the maintainer's personal accounts. The plan is for UDR to own them
  all, with the app at `dredgers.urbandataresponse.org` (see [decisions](decisions.md),
  2026-12-30). The sign-in moves with the app, so this doesn't need the publishing OK.
  Nothing moves until the project lead agrees (not yet asked: the email is drafted, not
  sent).
  Once agreed:
  - [ ] Get added to UDR's GitHub organization, with permission to create repos, and to a
    UDR organization on Supabase (both requests are in the drafted email to Edlando).
  - [ ] Transfer the GitHub repo. Its secrets move with it, so just check that the daily
    load's four are there.
  - [ ] Transfer the Supabase project. This can't be undone. Supabase won't transfer a
    project with a GitHub connection, so disconnect that first if there is one.
  - [ ] Set up the app again in a UDR Render account (README, "Streamlit app"), with its
    `secrets.toml` sent privately, not by email.
  - [ ] Point the subdomain at the new Render service (custom domain plus a CNAME record).
  - [ ] Add `https://dredgers.urbandataresponse.org/oauth2callback` to the Google sign-in
    client, and set the same `redirect_uri` in `secrets.toml`.
  - [ ] Check sign-in on the new address, then shut down the old Render service.
- [ ] **Link the GitHub repo from the dashboard?** (not asked yet). It's public and would
  show how every number is computed. Ask the project lead together with the hosting item,
  since moving the repo to UDR's account would change the link. Before
  linking: add a license (with none, others may read the code but not reuse it; MIT for
  the code, with a note that the data belongs to its sources), and scan the full git
  history for secrets and personal data.

## Data

- [ ] **Confirm the RTA zone boundaries** (small). `site_zones` assigns each site to a
  cleanup area by applying the published street boundaries to its latitude. Four sites
  sit within ~50 m of a line: `Third_St`, `Bond_St` and `WholeFoodsWest` at the 3rd St
  boundary, and `Hamilton_Bridge` at the Hamilton Ave one. EPA states RTA1 includes part
  of the 5th Street turning basin, which lies south of 3rd St, so the real boundary isn't
  a clean latitude cut. Check them against EPA's own RTA figure before any finding leans
  on them.
- [ ] **Is the Advisory Tracker still kept?** Its last entry is June 2026, so the log has
  gone quiet. Ask Corinne; if nobody keeps it, scraping DEP's waterbody-advisory page
  daily is the replacement.
- [ ] **Load the Advisory Tracker's "Flushing Tunnel" tab** (daily % open, Aug 2025 on).
  Not loaded yet: its early dates lack a year.
- [ ] **Last Duro check.** Look in Drive `Dredger_Duro_Data/1_Raw_CSVs/` for any outing
  after Oct 18, 2024; if there is one, drop it in `data/duro/` and re-run `duro.py`.
- [ ] **Flag the Feb 2024 dissolved-oxygen readings** in the database (see "Data quirks"
  in the README); check the "Duro Sonde Calibration Notes" doc in Drive first.
- [ ] **Finalize the observation form's organism checklists** (placeholders, marked TODO
  in the Apps Script) before promoting the form.
- [ ] **Open the two unresolved Drive shortcuts by hand** ("2023 CWQT: ALL SITES" and the
  DEP Harbor Water Quality one; see the README's "Drive sources already ruled out").
- [ ] **Port the wind-name to degrees mapping** from the retired R weather script.

### Optional

- [ ] **Rainfall precision.** If gauge-accurate local rainfall ever matters more than
  convenience, NOAA NCEI's Central Park record (free, needs a token) is the upgrade (see
  [decisions](decisions.md)). Against CWQT's own Central Park figures, `weather`
  correlates 0.67 across 450 sample days.
- [ ] **Observed water level.** `tide_predictions` holds astronomical predictions for a
  station with no sensor. For storm surge, plausibly relevant to CSO and fish-kill
  events, the nearest real gauge is The Battery (8518750, product `water_level`); the
  same loader would extend to it.
- [ ] **CSO events: no source found** (checked 2026-11-11). The NY Open Data "Combined
  Sewer Overflows" dataset (ephi-ffu6, and its Drive copy) is a 2015 list of outfalls,
  not events; for NYC's outfalls it only says "visit facility website". Its 16 Gowanus
  outfalls are in `db/sites.csv` (kind `cso outfall`). The closest event record is
  `waterbody_advisories`: DEP posts an advisory when it models an overflow. Event data
  would have to come from DEP directly.
- [ ] **RTA2 gaps.** 17 of the 113 RTA2 report PDFs yielded no rows: weeks 1 to 8 (Jun
  to Aug 2024) use an earlier table layout with a `9SB` station and merged cells that
  defeat extraction (recoverable with parser work); a few holiday or shutdown weeks
  genuinely have no tables; and a handful (weeks 60, 64 to 65, 80, ...) have
  image-rendered appendices, OCR-only. Early RTA2 reports also carry an Appendix B with
  dissolved oxygen tables (Ambient/9SB) that nothing captures yet, a candidate future
  table (with the RTA1-era `GRT_ReportData` DO readings).
- [ ] **Recover `together_data.xlsx`'s unused columns** (~5,300 readings) if someone gets
  the buoy deployment schedule from GRT (see "Data quirks" in the README).

## Drive and operations

- [ ] **Move the observation Google Form and its response sheet** from the owner's My
  Drive into the shared drive's `Observational Survey` folder, and rename the Apps Script
  project ("Untitled project").
- [ ] **Bus factor:** have a second person run `python main.py` from a clean clone, so
  the pipeline doesn't live in one head (see "Operating notes" in the README).
- [ ] *Optional:* **a second Supabase project as a dev target**, if the schema starts
  changing often. Free tier; point `.env` at it while testing a loader, then switch back.
  Cheaper alternative: a read-only role for exploration, keeping the full-rights role for
  deliberate migrations.

## Done

Last cleared: 2026-12-30

### Publishing and ownership

- [x] Dentons Pond on the map (2026-12-09), at the 2013 testing spot the project lead sent
  on 2026-11-24.
